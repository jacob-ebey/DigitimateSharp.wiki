## Expanded example

```C#
/// <summary>
/// Used as the email for the digitimate session.
/// </summary>
const string DEVELOPER_EMAIL = "your_email@goes.here";

...

/// <summary>
/// Verify a user moblile number by sending a code
/// to their phone and prompting for the input and
/// verify it against the server.
///</summary>
async bool VerifyNumber(string mobileNumber)
{
	// Create a new Digitimate validator
	Digitimate validator = new Digitimate(DEVELOPER_EMAIL);
	
	// Send the code and once the task completes
	Result sendResult = await validator.SendCodeAsync(mobileNumber);

	// Check to see if there were any issues
    if (!sendResult.OperationSuccessful) 
    	return false;

    // Ask for the code from the user and validate it against
    // the server
    CheckCodeResult checkResult = 
    	await validator.CheckCodeAsync(phoneNumber, AskForCodeSendToPhone())

    // Check to see if the check was successful
    if (!checkResult.OperationSuccessful)
    	return false;

	return true;
}
```