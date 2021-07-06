# Tutorials

#### First access tutorial

- [First access to Leapp](https://github.com/Noovolari/leapp/wiki/first-access)

Other tutorials are grouped by Access Strategy.

#### AWS Plain Access

![Plain Access Schema](https://github.com/Noovolari/leapp/wiki/images/AWS_PLAIN_ACCESS_SCHEMA.png)

*Plain Access Schema*

- [Create a Plain Strategy with Leapp](https://github.com/Noovolari/leapp/wiki/aws-plain-access)

#### AWS Federated Access

![Federated Access Schema](https://github.com/Noovolari/leapp/wiki/images/AWS_FEDERATED_ACCESS_SCHEMA.png)

*Federated Access Schema*

- Federation between G Suite and AWS
    - [G Suite Federation Setup](https://github.com/Noovolari/leapp/wiki/gsuite-federation)
    - [AWS Federation Setup](https://github.com/Noovolari/leapp/wiki/aws-federation-setup)
- [Enable role federated access](https://github.com/Noovolari/leapp/wiki/enable-role-federated-access)
- [Assign role to G Suite Principal](https://github.com/Noovolari/leapp/wiki/assign-role-to-g-suite-principal)
- [Create a Federated Strategy with Leapp](https://github.com/Noovolari/leapp/wiki/create-a-federated-strategy-with-leapp)

#### AWS SSO
Leapp with [AWS Single Sign On](https://aws.amazon.com/single-sign-on/) offers a unique advantage: the ability to make AWS SSO compatible with virtually any 
tool or library that uses AWS credentials. If you are refraining from using AWS ORGANIZATION and AWS SSO 
because of incompatibilities with any of your daily tools or/and libraries, Leapp is the tool for you.

![image](https://github.com/Noovolari/leapp/wiki/images/AWS_SSO_USE_CASE.png)

*AWS SSO schema*

- [AWS SSO Setup in Leapp](https://github.com/Noovolari/leapp/wiki/aws-sso)

#### AWS Truster Access
Supported Trusted Strategies:
- **Truster from AWS Federated Account** - :white_check_mark:
- **Truster from AWS Plain Account** - :white_check_mark:
- **Truster from AWS SSO Account** - :white_check_mark:

If you want to learn more about *truster accounts* and to understand why they can be useful, please have a look [here](https://medium.com/leapp-cloud/aws-sso-vs-cross-account-role-based-iam-access-why-and-how-to-use-roles-2521517d28e1).
**Access Schemas and tutorials**

![Truster Access Schema Through Plain](https://github.com/Noovolari/leapp/wiki/images/AWS_TRUSTER_THROUGH_PLAIN_ACCESS_SCHEMA.png)

*Truster Access Schema through Plain*

![Truster Access Schema Through Federated](https://github.com/Noovolari/leapp/wiki/images/AWS_TRUSTER_THROUGH_FEDERATED_ACCESS_SCHEMA.png)

*Truster Access Schema through Federated*


- Follow the **Federation between G Suite and AWS**, **Enable role federated access**, 
and **Assign role to G Suite Principal** tutorials listed in **AWS Federated Access** Strategy.
- [Create Trust Relationship between Federated Role/Cloud User and Truster Role](https://github.com/Noovolari/leapp/wiki/create-trust-relationship)
- [Create a Truster Strategy with Leapp](https://github.com/Noovolari/leapp/wiki/create-a-truster-strategy-with-leapp)
- [AWS Trustee via AWS Single Sign On](https://github.com/Noovolari/leapp/wiki/AWS-Trustee-via-AWS-Single-Sign-On)
#### Azure Access

![Azure Access Schema](https://github.com/Noovolari/leapp/wiki/images/AZURE_FEDERATED_ACCESS_SCHEMA.png)

*Azure Access Schema*

- Federation between G Suite and Azure
    - [Azure G Suite Federation](https://github.com/Noovolari/leapp/wiki/azure-gsuite-federation)
- [Create an Azure Strategy with Leapp](https://github.com/Noovolari/leapp/wiki/create-an-azure-strategy-with-leapp)

#### AWS SSM EC2 connect

Leapp allows for easy connection to a remote instance through AWS SSM.

- [AWS SSM EC2 Connect](https://github.com/Noovolari/leapp/wiki/AWS-SSM-EC2-Connect)

#### Leapp Quick list
The quick list is the component in Leapp that helps you manage all your sessions
together. You'll probably pass most of your time here so this is a quick list tutorial on how it works!

- [Manage Leapp Quick List](https://github.com/Noovolari/leapp/wiki/quick-list)