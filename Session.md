The **Session** is a Leapp container for a Service Provider credential set. It has the following *interface*:

```
export interface Session {
  id: string;
  profile: string;
  lastStopDate: string;
  active: boolean;
  loading: boolean;
  complete: boolean;
  account: Account;
}
```
*id* is a unique UUIDv4 signature that identifies the session.

*profile* is the [named profile](https://github.com/Noovolari/leapp/wiki/AWS-Named-Profiles) for the session.

*account* is the Service Provider account for which you can generate a set of credentials.

The session is essentially what you click on the UI when generating a credential set

## Session Options

Every session has a set of [options](#) that you can manage directly form the main list.