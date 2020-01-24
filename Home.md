Table of Contents
=================

   * [demonnic.Stopwatch](#demonnicstopwatch)
      * [Installation](#installation)
   * [Functions!](#functions)
      * [demonnic.Stopwatch:new(options)](#demonnicstopwatchnewoptions)
         * [examples](#examples)
      * [demonnic.Stopwatch:start()](#demonnicstopwatchstart)
      * [demonnic.Stopwatch:stop()](#demonnicstopwatchstop)
      * [demonnic.Stopwatch:reset()](#demonnicstopwatchreset)
      * [demonnic.Stopwatch:adjust(time)](#demonnicstopwatchadjusttime)
      * [demonnic.Stopwatch:getTime(format)](#demonnicstopwatchgettimeformat)
         * [examples](#examples-1)
      * [demonnic.Stopwatch:getTimeTable()](#demonnicstopwatchgettimetable)
         * [example](#example)
      * [demonnic.Stopwatch:getExpandedTable()](#demonnicstopwatchgetexpandedtable)
         * [example](#example-1)
      * [demonnic.Stopwatch:isRunning()](#demonnicstopwatchisrunning)
      * [demonnic.Stopwatch:enablePersistence()](#demonnicstopwatchenablepersistence)
      * [demonnic.Stopwatch:disablePersistence()](#demonnicstopwatchdisablepersistence)
      

# demonnic.Stopwatch
---

With the new stopwatch functionality in Mudlet 4.4 I want to wrap it in a stopwatch object for use in some of my scripts. I also added a little bit of functionality.

## Installation
Download the latest xml or mpackage from the [Releases](https://github.com/demonnic/stopwatches/releases) page, and install it using the Mudlet package manager. Requires Mudlet 4.4.0+

# Functions!

## demonnic.Stopwatch:new(options)
---

Creates and returns a new stopwatch. Options is a table, with the following valid options
```lua
options = {
  name = "myStopwatchName", --name to use for the stopwatch. Will be passed in to createStopWatch(). Will generate a name if one is not provided
  startAt = 5, --defaults to 0. Pass a negative number to have the stopwatch count up from there.
  persistence = false, --will enable persistence on the stopwatch if this is set. 
}
```

### examples
---

```lua
-- creates a stopwatch with the name 'testwatch'
myTestWatch = demonnic.Stopwatch:new({name = "testwatch"})

-- creates a stopwatch with the name 'testwatch2' that starts at -10 seconds
secondTestWatch = demonnic.Stopwatch:new({name = "testwatch2", startAt = -10})
```

## demonnic.Stopwatch:start()
---

Starts the stopwatch

## demonnic.Stopwatch:stop()
---

Stops the stopwatch

## demonnic.Stopwatch:reset()
---

Resets the stopwatch to 0

## demonnic.Stopwatch:adjust(time)
---

Adjusts the time on the stopwatch by `time` seconds

## demonnic.Stopwatch:getTime(format)
---

Returns the time from the stopwatch. If format is omitted or passed as "" it will return the stopwatch time in seconds.milliseconds format, just like getStopWatchTime() does. Alternately, you can pass a format string kind of like getTime() for Mudlet, with the following replacements:

```lua
-- "hh" is hours with leading 0 (00 - 24)
-- "h" is hours without leading 0 (0-24)
-- "mm" is milliseconds with leading 0s (000 - 999)
-- "m" is milliseconds without leading 0s (0-999)
-- "MM" is minutes with leading 0s (01 - 59)
-- "M" is minutes without leading 0s (1-59)
-- "dd" is days with one leading 0 (0 - ...)
-- "d" is days without leading 0 (0 - ...)
```

### examples
---

```lua
mySW:getTime()
-- returned 432.535

mySW:getTime("hh:MM:ss:mm")
-- returned "00:07:12:961" shortly after.
```

## demonnic.Stopwatch:getTimeTable()
---

Wrapper for getStopWatchBrokenDownTable(timerID)

### example
---

```lua
mySW:getTimeTable()
--[==[ returned
{
  minutes = 20,
  negative = false,
  milliSeconds = 866,
  hours = 1,
  days = 0,
  seconds = 18
}
--]==]
```

## demonnic.Stopwatch:getExpandedTable()
---

Returns the expanded table which represents the timer, as seen in the output of getStopWatches(). 

### example
---

```lua
mySW:getExpandedTable()
--[==[ returned
{
  isPersistent = false,
  elapsedTime = {
    minutes = 15,
    seconds = 17,
    negative = false,
    milliSeconds = 398,
    hours = 0,
    days = 0,
    decimalSeconds = 917.398
  },
  name = "test",
  isRunning = true
}--]==]
```

## demonnic.Stopwatch:isRunning()
---

Returns true if the timer is running, false if it is not.

## demonnic.Stopwatch:enablePersistence()
---

Enables persistence on the stopwatch

## demonnic.Stopwatch:disablePersistence()
---

Disables persistence on the stopwatch
