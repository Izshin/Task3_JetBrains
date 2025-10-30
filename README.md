## setWaitingInterval Code Review Changes

This is the document where I go into detail about the reviews and issues found. As I stated in the introduction, I found 5 main issues I will go into detail about later in this document.

## Original functionality explanation

To review a piece of code, first you must understand what it does. This section is completely skippable, but I wanted to explain in my own words what the code does to provide further clarification for my reviews.

The purpose of this code is to manage the execution of functions over time. It does this by creating a map that associates a function’s unique ID with a corresponding repetition interval. It also provides methods to stop the execution of a function based on that ID.

For example, if I have function1 and function2, and I want the first one to repeat after 2, then 4, and finally every 5 seconds, while the second one repeats after 3, then 6, then 7 seconds repeatedly, the code would assign ID 1 to function1 and ID 2 to function2, linking them to their respective timeout lists as follows:

1: [5,4,2] --> ID 1 corresponds to function1

2: [7,6,3] --> ID 2 corresponds to function2

The code pops the last value when `setWaitingInterval` is invoked, so this is how it would look if `setWaitingInterval` was invoked (and worked as intended) for function1 and function2:

1: [5,4] --> function1 will take 2 seconds to execute again

2: [7,6] --> function2 will take 3 seconds to execute again

After 3 seconds, both function1 and function2 times will have elapsed and both would have executed once, so:

1: [5] --> function1 will take 3 seconds to execute again, because 1 second has elapsed since the first 2 second reset.

2: [7] --> function2 will take 6 seconds to execute again


After that, function1 will repeat every 5 seconds and function2 every 7 seconds, until `clearWaitingInterval` is invoked with either ID 1 or 2, stopping the corresponding function.

## Key Changes (from major to minor)

### 1. Fixed global variables

**Problem in Original:**
The original code used the global `waitingIntervalId` and updated it directly in the `setWaitingInterval` function. This would not be a problem if a copy of that ID were stored in the function, but because it was not, each time a function executed again it's ID would be updated overwritting another.

**Solution in Reviewed:**
```typescript
// Before
waitingIntervalId += 1;
function internalHandler(...argsInternal: any[]): void {
    // Uses global waitingIntervalId
    map.set(waitingIntervalId, ...)
}
```
When you call `setWaitingInterval` more than once for two different functions, the first one could be updated with the ID of the second one. Using the same example we've used before we would have something like this:

1st execution:

1: [5,4] --> function1 will take 2 seconds to execute again

2: [7,6] --> function2 will take 3 seconds to execute again

After 2 seconds:
1: [5,4] --> ID 1 remains in the map but no longer updates; it's now a stale entry.

2: [5] --> function1 will now have ID 2, as it overwrites function2's slot because it uses the global `waitingIntervalId`.

To solve this I proposed this change:

```typescript
// After
waitingIntervalId += 1;
const currentId = waitingIntervalId;
// Using a unique copy of waitingIntervalId, so it doesn't change during next calls
function internalHandler(): void {
    // Uses local currentId - thread safe
    map.set(currentId, ...)
}
```

I believe this way it would work fine, because `internalHandler` now sets the map with `currentId`, which is stored individually for each call of `setWaitingInterval`, as if each function now had a `setWaitingInterval` "backpack" containing its ID and all the `setWaitingInterval` parameters.


### 2. Incorrect args spreading

**Problem in Original:**
This was a major issue where the `args` argument was incorrectly given to the handler function. Instead of passing the necessary arguments one by one (e.g., `arg1, arg2, arg3`), they were passed as a list `[arg1, arg2, arg3]`. Luckily, this had an easy solution.

**Solution in Reviewed:**
```typescript
// Before
function internalHandler(...argsInternal: any[]): void {
    handler(argsInternal); // This is what causes the issue
    map.set(
        waitingIntervalId,
        window.setTimeout(internalHandler, getLastUntilOneLeft(timeouts), ...args)
    );
}
```
If no three dots are given in the function declaration (as in `...argsInternal`), the args will be passed as a list. Instead, doing this passes the arguments the intended way:

```typescript
// After
function internalHandler(): void { // Changes here, removed unnecessary argsInternal (explained later)
    handler(...args); // Changes here, to directly use args with spread
    map.set(
        currentId,
        window.setTimeout(internalHandler, getLastUntilOneLeft(currentTimeouts))
        // Removed unnecessary args spreading (explained later)
    );
}
```
I've added the three dots necessary for the correct passing of the arguments.


### 3. Improved Memory Management

**Problem in Original:**
I don't know if this was intended or not, but I found this to be a non-critical issue. When the `clearWaitingInterval` function was called the interval was cleared and the function stopped, but the map entry was left hanging there empty.

**Solution in Reviewed:**
```typescript
// Before
export function clearWaitingInterval(intervalId: number): void {
    const realTimeoutId = map.get(intervalId);
    if (typeof realTimeoutId === 'number') {
        clearTimeout(realTimeoutId);
        //Does not delete map entry
    }
}
```
As you can see, the map entry was not cleared out.

```typescript
// After
export function clearWaitingInterval(intervalId: number): void {
    const realTimeoutId = map.get(intervalId);
    if (typeof realTimeoutId === 'number') {
        map.delete(intervalId);
        // Deletes map entry
        clearTimeout(realTimeoutId);
    }
}
```
Now we delete the map entry and clear the timeout. The deleted IDs are not used again, though (if we deleted ID 1, ID 1 will never be used again). Changing this would require to further modify  the code and I wanted to keep it as close to the original as possible.

### 4. Prevented original Array Mutation

**Problem in Original:**
This did not affect execution but it was a bad coding practice, as it modified the original array instead of creating a copy. If in the future the code needed to reset the timeouts back to their original values, after a few repetitions it wouldn’t be possible, since the original array would had already been modified.

**Solution in Reviewed:**
```typescript
const currentTimeouts = [...timeouts];
// Copy the current timeouts so getLastUntilOneLeft does not modify the original array
```
Now, if we wanted to access the original array after code execution we could do so by calling `[...timeouts]`, making it easier to alter some aspects of the code's functionality in the future.

### 5. Fixed Argument Passing

**Problem in Original:**
Another issue that did not affect execution but added redundant code.

**Solution in Reviewed:**
```typescript
// Before
function internalHandler(...argsInternal: any[] /* Unnecessary spreading */): void {
    handler(argsInternal); // Passes array (the issue we mentioned before)
    map.set(
        waitingIntervalId,
        window.setTimeout(internalHandler, getLastUntilOneLeft(timeouts), ...args) // Unnecessary spreading
    );
}
```
Passing the `...argsInternal` argument was not necessary since we have the original `args` stored in the `setWaitingInterval` variables. As I mentioned before, each function has its own `setWaitingInterval` "backpack" and in this "backpack" args are stored.

```typescript
// After
function internalHandler(): void {
    handler(...args); // The issue we commented on before corrected
    map.set(
        currentId,
        window.setTimeout(internalHandler, getLastUntilOneLeft(currentTimeouts))
        // Removed unnecessary args spreading
    );
}
```
I just removed the unnecessary args spreading.

This change also raised a quick food for thought: I considered creating a copy of `args` the same way I did for `timeouts`, but I opted against it since `timeouts` actually change in every recursion, while both the handler function and args do not change. Creating a copy here would have added complexity without any real benefit.



## Conclusion
The idea behind the code was great timing worked fine, and the concept is smart. It just needed a little polish to be fully ready. Honestly I've never reviewed code before and, not going to lie, I thought it would be tedious, but it turned out to be surprisinglyeducational and fun, in it's own way.

