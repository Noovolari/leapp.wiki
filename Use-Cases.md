# Supported Providers
## Cloud Providers
- **AWS** - :white_check_mark:
- **AZURE** - :white_check_mark:
- **GCP** - :soon:
- **Alibaba Cloud** - :soon:
## Identity Providers
- **G Suite to AWS** - :white_check_mark:
- **Okta to AWS** - :white_check_mark:
- **OneLogin to AWS** - :white_check_mark:
- **G Suite to Azure** - :white_check_mark:
- **AZURE AD to Azure** - :white_check_mark:
- **AZURE AD to AWS** - :soon:
- **AWS Single Sign-On** - :white_check_mark:


# Use Cases
Our use cases are hereby presented to give you a hint on how Leapp can be of help to depend on the type of setup 
you have in your company and what kind of credentials you need to get.

<br/>

## AWS IAM User Access Method
Store AWS IAM User's Access Keys in your System Vault through Leapp. 
Leapp automatically manages **Access Key ID** and **Secret Access Key** in your AWS credentials, 
generating temporary credentials for them.

<br/>

**No credentials** are stored in Leapp. 

<br/>

Please see [Vault strategy](https://www.github.com/Noovolari/leapp/wiki/vault-strategy) for more information.

<br/>

![Plain Access Use-case](https://github.com/Noovolari/leapp/wiki/images/plain-gif.gif)

See setup [tutorial](https://www.github.com/Noovolari/leapp/wiki/tutorials)

*Note: it's possible to assign an MFA device to a plain session. Please see [MFA section](https://github.com/Noovolari/leapp/wiki/mfa) for more details.*

<br/>

## AWS IAM Federated Role Access Method
Federation is established between **G Suite**, **Okta**, **OneLogin** and **AWS**. No more AWS credentials 
management is needed. 

Leapp allows you to get to cloud resources with company email and password.

<br/>

![Federated Access Use-case](https://github.com/Noovolari/leapp/wiki/images/federated-gif.gif)

See setup [tutorial](https://www.github.com/Noovolari/leapp/wiki/tutorials)

<br/>

## AWS Single Sign-On Role Access Method
Access to your AWS Accounts through Leapp and let the App manage all the available session to generate Temporary Access and Secret keys.

<br/>

![AWS SSO video](https://github.com/Noovolari/leapp/wiki/images/AWS_SSO.gif)

See setup [tutorial](https://www.github.com/Noovolari/leapp/wiki/tutorials)

<br/>

## AWS IAM Role Chained Access Method
Access to an Aws Account Role via another AWS Account role or an IAM user, thanks to a cross-account role available via [STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html).

<br/>

In this access strategy a **Truster Role** or a **Plain User** is assumed by a **federated role**.

<br/>

![Truster Access Use-case](https://github.com/Noovolari/leapp/wiki/images/truster-gif.gif)

See setup [tutorial](https://www.github.com/Noovolari/leapp/wiki/tutorials)

<br/>

*Note: it's possible to apply MFA to a truster session by setting it on the plain account it relies on. Please see [MFA section](https://github.com/Noovolari/leapp/wiki/mfa) for more details.*

<br/>

## Azure Access Method
Use Leapp to do Single Sign On with G Suite on Azure to get access to your 
**Subscriptions**. In this use case is **mandatory** to have defined a Federation 
between Google and Azure. Leapp manage the login process for you to have Azure CLI 
ready to be used.

<br/>

![Azure Access Use-case](https://github.com/Noovolari/leapp/wiki/images/azure-gif.gif)

See setup [tutorial](https://www.github.com/Noovolari/leapp/wiki/tutorials)
