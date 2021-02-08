Leapp allows to create a Truster account by federating to an AWS SSO account the same way you would do with a Federated or a Plain Account.
To do so, these are the requirements:

- Have access to an account with role capable of doing **assume role**
- Have your accounts already synchronized with AWS SSO

To create a trusted strategy click on the "+" button in the top-right corner of Leapp.

<img width="406" alt="Screenshot 2021-02-08 at 15 20 53" src="https://user-images.githubusercontent.com/9497292/107231400-8eaafb80-6a20-11eb-9cdc-875e33154c5e.png">

Then in the page select "AWS" for cloud provider and then "Truster" for strategy.

<img width="406" alt="Screenshot 2021-02-08 at 15 20 53" src="https://user-images.githubusercontent.com/9497292/107232215-7091cb00-6a21-11eb-8e19-bdb41e421178.png">

Here you can add an **Alias**, the **Account Number** of the account you want to assume. The **Default Region** for this session (which can also be [changed](https://github.com/Noovolari/leapp/wiki/Change-Session-Region-Location) later).

You also need to select the **AWS SSO account you want to use as Federated** and the role which allows to do **assume role** on this truster account. Then finalize the insertion by pressing "Save".

<img width="406" alt="Screenshot 2021-02-08 at 15 21 55" src="https://user-images.githubusercontent.com/9497292/107232578-d8e0ac80-6a21-11eb-933f-de4c27f0fa06.png">