## DigitimateSharp [![Build status](https://ci.appveyor.com/api/projects/status/424l99eatqoihkls/branch/master?svg=true)](https://ci.appveyor.com/project/jacob-ebey/digitimatesharp/branch/master)

**No signup required. Free. Open source.**

DigitimateSharp is a C# client for [digitimate](https://github.com/digitimate/digitimate), the legitimately easiest way to verify user's mobile numbers via SMS in two easy steps.

## Easy To Use
Verifying a user's mobile number via SMS is so easy it only requires two steps
```C#
// Create a new Digitimate validator
Digitimate validator = new Digitimate(DEVELOPER_EMAIL);

// Send the code to the user
Result sendResult = await validator.SendCodeAsync(mobileNumber);

// Ask for the code from the user and validate it against the server
CheckCodeResult checkResult = await validator.CheckCodeAsync(phoneNumber, AskForCodeSentToPhone());
```

## FAQ
For a FAQ visit [http://www.digitimate.com/](http://www.digitimate.com/)