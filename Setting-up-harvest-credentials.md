- Login to [harvest](https://id.getharvest.com/developers)


![alt text](https://github.com/wilau2/harvest-balance-calculator/blob/master/.github/harvest_creds_creation_step1.png)

![alt text](https://github.com/wilau2/harvest-balance-calculator/blob/master/.github/harvest_creds_creation_step2.png)

![alt text](https://github.com/wilau2/harvest-balance-calculator/blob/master/.github/harvest_creds_creation_step3.png)

- create a `config.json.secret` file at the root of the project with the following configuration and replace the placeholders.

```json
{
    "harvest": {
        "accountId":"superSecretAccountId",
        "authorization":"Bearer superSecretBearerAuthorizationToken"
    }
}
```