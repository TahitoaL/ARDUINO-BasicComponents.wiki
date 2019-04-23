# BasicTimer

Acts like a timer.

## Constructor

```C++
new BasicTimer(int seconds, int milliseconds = 0);
new BasicTimer(BasicDuration const& duration);
```

## Methods

Initializes the timer
```C++
void init();
```
Check if the duration provided during the instantiation has elapsed since the last initialization
```C++
boolean timeIsUp();
```
Get the duration elapsed since the last initialization
```C++
long getTime();
```
Get the duration provided during the instantitation
```C++
long getDurationValue();
```

## Attributes
Duration provided during the instantiation
```C++
long _milliseconds;
```
Date corresponding to the last initialization of the timer
```C++
long _timeStart;
```