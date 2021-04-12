# How to create a Federated Account for AWS with Leapp

If this is your first time accessing Leapp please follow this guide: [First setup](FIRST_SETUP.md).

1) From your quick list click on the "+" button located on the top-right corner of the app

![CREATE FEDERATED ACCOUNT 1](images/CREATE_GENERIC_1.png)

You'll be presented with the **Provider Selection** screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 23 00" src="https://user-images.githubusercontent.com/9497292/114393749-ac205100-9b9a-11eb-94a2-726377d6023b.png">

2) Choose "**AWS**" as a Cloud Provider, than you'll be presented with the **Access Strategy** selection screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 23 15" src="https://user-images.githubusercontent.com/9497292/114393732-a7f43380-9b9a-11eb-9429-7aec7cc600b7.png">

Select "**Federated**" as the Access Strategy.

3) As the last screen you'll be presented with the actual account creation screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 47 28" src="https://user-images.githubusercontent.com/9497292/114396603-07077780-9b9e-11eb-9d22-590d5236a208.png">

- **AWS Profile**: here you can select (ora add by writing and pressing ENTER) a named profile to use for this credential set, base one is "default"
- **Account Alias:** choose a unique name suitable to recognize the Access Strategy.
- **Account Number**: Grab the account number from your aws account (Go to IAM service and check for the bottom-left screen).

    ![CREATE FEDERATED ACCOUNT 5](images/CREATE_GENERAL_3.png)

- **Role**: Write the name of the role you want to assume inside your Federated Account.
- **Region**: select the region you want to start your session in.
- **SAML 2.0 Url**: here you can select (ora add by writing and pressing ENTER) a SAML URL to use with your Federated Account. 
- **IdpARN**: Is the Idp ARN you can recover by going into your AWS Account → IAM service → Identity Providers → Select your GSUITE federation → copy the ARN value as shown in the screenshot:

    ![CREATE FEDERATED ACCOUNT 6](images/CREATE_FEDERATED_3.png)

Finally press **Save**.
