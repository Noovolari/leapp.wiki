# How to create a Plain Account for AWS with Leapp

If this is your first time accessing Leapp please follow this guide[link a first access guide].

1) From your quick list click on the "+" button located on the top-right corner of the app

![](images/CREATE_GENERIC_1.png)

You'll be presented with the **Provider Selection** screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 23 15" src="https://user-images.githubusercontent.com/9497292/114393732-a7f43380-9b9a-11eb-9429-7aec7cc600b7.png">

2) Choose "**AWS**" as a Cloud Provider, than you'll be presented with the **Access Strategy** selection screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 23 00" src="https://user-images.githubusercontent.com/9497292/114393749-ac205100-9b9a-11eb-94a2-726377d6023b.png">

Select "**Plain**" as the Access Strategy.

3) As the last screen you'll be presented with the actual account creation screen:

<img width="509" alt="Screenshot 2021-04-12 at 15 07 20" src="https://user-images.githubusercontent.com/9497292/114399337-1b00a880-9ba1-11eb-83fd-68bdd57dde2e.png">

- **Account Alias:** choose a unique name suitable to recognize the Access Strategy.
- **Account Number**: Grab the account number from your aws account (Go to IAM service and check for the bottom-left screen).

    ![](images/CREATE_GENERAL_3.png)
- **User**: Write the name of the user you want to use inside your Plain Account.
- **Access Key / Secret Key:** get the credentials from your IAM User as shown below:

    ![](images/CREATE_PLAIN_2.png)

Here you can also set a new MFA device by clicking on "Manage" in the AWS console at the voice *Assigned MFA device*. **IF** an MFA **arn** is inserted in the form field, then Leapp will ask for MFA token before trying to generate temporary credentials. Please also refer to this section about [limits](https://github.com/Noovolari/leapp/wiki/Limited-role-permissions-for-AWS-plain-account) in the plain account.  

Finally press **Save**.
