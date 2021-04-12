## NOTE: to create a truster account you either need a Federated, Plain or SSO account first.

# How to create a Truster Account from a Federated Account for AWS with Leapp

If this is your first time accessing Leapp please follow this guide[link a first access guide].

1) From your quick list click on the "+" button located on the top-right corner of the app

![](images/CREATE_GENERIC_1.png)

You'll be presented with the **Provider Selection** screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 23 00" src="https://user-images.githubusercontent.com/9497292/114393749-ac205100-9b9a-11eb-94a2-726377d6023b.png">

2) Choose "**AWS**" as a Cloud Provider, then you'll be presented with the **Access Strategy** selection screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 23 15" src="https://user-images.githubusercontent.com/9497292/114393732-a7f43380-9b9a-11eb-9429-7aec7cc600b7.png">

Select "**Truster**" as the Access Strategy.

3) As the last screen you'll be presented with the actual account creation screen:

<img width="512" alt="Screenshot 2021-04-12 at 14 15 32" src="https://user-images.githubusercontent.com/9497292/114393297-269ca100-9b9a-11eb-8720-2158fbf52412.png">

- **AWS Profile**: here you can select (ora add by writing and pressing ENTER) a named profile to use for this credential set, base one is "default"
- **Account Alias:** choose a unique name suitable to recognize the Access Strategy.
- **Account Number**: Grab the account number from your AWS account (Go to IAM service and check for the bottom-left screen).
- **Region**: the region to start this credential set into once the section is active. You can always add a default one from option panel

<img width="512" alt="Screenshot 2021-04-12 at 14 15 32" src="https://user-images.githubusercontent.com/9497292/114393297-269ca100-9b9a-11eb-8720-2158fbf52412.png">

- **Role**: Write the name of the role you want to assume inside your Starting Account.
- **Starting Account**: select one of your previously created Starting Account (Federated, Plain, SSO). This will enable a Role to be chosen for the Starting Role as well. If you're coming from a Plain Account, the role is not needed and Leapp will generate a placeholder for it here.
- **Starting Role**: verify that the starting role set by Leapp is the one you expect to be used for **assume role**.

     

Finally press **Save**.
