## Mobile Effects
***
### You can make a vibration
```c#
//MobileEffectVibration an enum of the vibration length (SMALL, MEDIUM, BIG)
MobileEffect.VibrationEffect(MobileEffectVibration type);
```
***
### You can turn on the phone flashlight for a moment
```c#
MobileEffect.SetOnFlashlight(bool state, float durationS);
```