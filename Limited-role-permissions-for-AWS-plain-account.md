There are some limitations to which APIs a plain account can call through Leapp if no MFA device is set-up for the user.

When generating credentials for plain accounts, under the hood we call STS's get-session-token API, through which we generate short-term credentials that come with some limitations (if MFA information is not included in the request), as described in this [link](https://docs.aws.amazon.com/STS/latest/APIReference/API_GetSessionToken.html). In particular, we want to highlight a statement:

> The temporary security credentials created by GetSessionToken can be used to make API calls to any AWS service with the following exceptions:
> You cannot call any IAM API operations unless MFA authentication information is included in the request.
> You cannot call any STS API except AssumeRole or GetCallerIdentity.

When experiencing limitations like the ones described in the docs, try to set up MFA for the specific IAM User; remember to add the MFA device in the plain account configuration, otherwise, Leapp will not ask for the MFA token before generating short-term credentials.