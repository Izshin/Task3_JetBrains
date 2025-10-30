# setWaitingInterval Code Review Changes

This is the doccument where I go in detail about the reviews and issues found, as I stated in the introduction, I found 4 main issues I will be going in detail over them next in this document. 

## Original functionality explanation 

To review a piece of code first you must understand what it does. This section is completely skippable but I wanted to explain in my own words what it does to provide further clarification for my reviews.

The purpose of this code is to manage the execution of functions over time. It does this by creating a map that associates a function’s unique ID with a corresponding repetition interval. It also provides methods to stop the execution of a function based on that ID.

For example, if I have function1 and function2, and I want the first one to repeat after 2, then 4, and finally every 5 seconds, while the second one repeats after 3, then 6, then 7 seconds repeatedly, the code would assign ID 1 to function1 and ID 2 to function2, linking them to their respective timeout lists as follows:

1: [5,4,2] --> ID 1 corresponds to function1
2: [7,6,3] --> ID 2 corresponds to function2

The code pops the last value when setWaitingInterval is invoked so this is how it would look if setWaitingInteval was invoked (and worked as intended) for function1 and function2:

1: [5,4] --> function1 will take 2 seconds to execute again
2: [7,6] --> function2 will take 3 seconds to execute again

After 3 seconds both function1 and function2 times will have elapse and this both would have executed once so:

1: [5] --> function1 will take 3 seconds to execute again, because 1 second has elapsed since the first 2 second reset.

2: [7] --> function2 will take 6 seconds to execute again


After that function1 will repeat over and over again each 5 seconds and function2 each 7 seconds, until clearWaitingInterval is invoked with either ID 1 or 2 stopping the correspondant function.

## Key Changes (from major to minor)

### 1. Fixed global variables

**Problem in Original:**
The original code used the global `waitingIntervalId` globally, and then updated it directly on the setWaitingInterval function. This would not be a problem if a copy of such ID was stored in the function but because it was not done this way each time a function was executed again, it's ID updated with it.

**Solution in Reviewed:**
```typescript
// Before
waitingIntervalId += 1;
function internalHandler(...argsInternal: any[]): void {
    // Uses global waitingIntervalId n
    map.set(waitingIntervalId, ...)
}
```
When you call setWaitInterval more than once for 2 different functions the first one would update with the ID of the second one, so in the overview case we would have something like:

1 st execution:

1: [5,4] --> function1 will take 2 seconds to execute again
2: [7,6] --> function2 will take 3 seconds to execute again

After 2 seconds:
1: [5,4] -->  ID 1 remains in the map but no longer updates, it's now a stale entry.

2: [5] --> function1 will now have ID 2, as it overwrites function2's slot because it uses the global waitingIntervalID

To solve this I propposed this change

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

In the reviewed code I believe it would work fine, because internalHandler now sets the map with currentId which is stored individually for each call of setWaitingInterval, as if each function now had a " setWaitingInterval backpack" containing it's ID and different parameters


### 2. Incorrect args spreading

**Problem in Original:**
This was a major issue where the args argument was gived incorrectly to the handler function. Instead of passing the necessary arguments one by one as in: arg1, arg2, arg3 they were given as a list [arg1,arg2,arg3] luckily this had an easy solution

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
If no thre dots are given in the function as in "...argsInternal" the args will be given as a list, instead doing this passes the arguments the intended way:

```typescript
// After
function internalHandler(): void { //Changes here, removed unnecesary args internal (will be explained later)
        handler(...args); //Changes here, to directly use args, with ...args (this issue)
        map.set(
            currentId,
            window.setTimeout(internalHandler, getLastUntilOneLeft(currentTimeouts)) 
            //Removed unnecesary args spreding (will be explained later)
        );
    }
```
I've added the three dots necessary for the correct passing of the arguments.


### 3. Improved Memory Management

**Problem in Original:**
I dont know if this was intended or not, but I found this to be a non-critical issue. When the clearWaitingInterval function was called the interval was cleared out but the map entry was left hanging there empty.

**Solution in Reviewed:**
```typescript
// Before
export function clearWaitingInterval(intervalId: number): void {
    const realTimeoutId = map.get(intervalId);
    if (typeof realTimeoutId === 'number') {
        clearTimeout(realTimeoutId);
    }
}
```
As you can see, the map entry was not cleared out

```typescript

// After
export function clearWaitingInterval(intervalId: number): void {
    const realTimeoutId = map.get(intervalId);
    if (typeof realTimeoutId === 'number') {
        map.delete(intervalId);
        // Deleted the map entry before clearing the timeout, to avoid empty entries
        clearTimeout(realTimeoutId);
    }
}
```
Now we delete the map entry and clear the timeout. The deleted ID's are not used again tho (if we deleted ID 1, ID 1 will never be used again), as this required more changes to the code and I wanted to keep it as close to the original as possible. 

### 4. Prevented original Array Mutation

**Problem in Original:**
This did not affect execution but it was a code malpractice, as it modified the original array instead of creating a copy of it, if the code had to be changed in the future and for example, needed to reset the times to the original set afte x number of repetitions, it could not do it

**Solution in Reviewed:**
```typescript
const currentTimeouts = [...timeouts];
// Copy the current timeouts so getLastUntilOneLeft does not modify the original array
```
Now if we wanted to access the original array list after code execution we could by just calling [...timeouts], being able to more easily alter some aspects of this code's functionality in the future.

### 5. Fixed Argument Passing

**Problem in Original:**
Another issue that did not affect the code execution but that was just redundant code. 

**Solution in Reviewed:**
```typescript
// Before
function internalHandler(...argsInternal: any[] /*Unnecesary spreading */ ): void {
    handler(argsInternal); // Passes array (the issue we mentioned before)
    map.set(
        waitingIntervalId,
        window.setTimeout(internalHandler, getLastUntilOneLeft(timeouts), ...args) // Unnecessary spreading (this issue)
    );
}
```
Passing the "...argsInteral" argument was not neccesary as we have the original args stored in the setWaitingInterval variables. As I mentioned before each function has its own "setWaitingInterval" backpack and in this "backpack" args are stored.

```typescript
// After
function internalHandler(): void {
    handler(...args); //The issue we commented before corrected
    map.set(
        currentId,
        window.setTimeout(internalHandler, getLastUntilOneLeft(currentTimeouts))
        // Removed unnecessary args spreading
    );
}
```
I just removed the unnecesary args spreading. 

And, to end this issue a quick food of thought: I was thinking about creating a copy of args the same I did for the timeouts. But I opted to not do it as timeouts actually change in every recursion, both the function itself (handler) and args does not change.





## Conclusion
The code had good ideas! I never faced a problem regarding the times of execution of certain functions and this is a clever solution. It just needed some tweaking and cleanup to be ready to fully implement and be used, I found this review to be both fun and entertaining. 
