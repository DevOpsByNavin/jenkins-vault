## Docs on Using Hashicorp Vaut on Jenkins

### Vault Setup

1. Enable the AppRole auth method:

```bash
vault auth enable approle
```

2. Create a policy

Write a policy using `hcl` file format.

![vault-policy](assets/vault-policy.png)

3. Create a approle attaching the policy

```bash
vault write auth/approle/role/jenkins token_policies=blogapp
```

3. Get a `roleid`

```bash
/ $ vault read auth/approle/role/jenkins/role-id
Key        Value
---        -----
role_id    4432259b-55a5-3a04-1aa6-363df462720d
```

4. Get a `secretid`

```bash
/ $ vault write -f auth/approle/role/jenkins/secret-id
Key                   Value
---                   -----
secret_id             5d191226-7631-6b89-d045-63a5dd7ed2ce
secret_id_accessor    a7f7f00a-546a-457f-9a90-bf5932f717bd
secret_id_num_uses    0
secret_id_ttl         0s
```

> Keep note of `role_id` and `secret_id`.


### Jenkins Setup

1. Get the plugin installed

![vault-plugin](assets/vault-plugin.png)

2. Add new credential of type AppRole.

![credential-type](assets/credential-type.png)

Inside there fill out `Role ID`, `Secret ID` and a credential name at `ID`.

3. Use it in a pipeline

Now the secrets can be accessible inside the pipeline through `withVault` function.

Here's a sample pipeline,

```Jenkinsfile
pipeline {
    agent any

    stages {
        stage("Vault Plugin Test") {
            steps {
                withVault([
                    vaultSecrets: [
                        [
                            path: 'kv/blogapp/backend1',
                            engineVersion: 2,
                            secretValues: [
                                [envVar: 'DB_USER', vaultKey: 'DB_USER']
                            ]
                        ]
                    ],
                    configuration: [
                        vaultCredentialId: 'jenkins-blogapp',
                        vaultUrl: 'https://example.com'
                    ]
                ]) {
                    sh '''
                        echo "Vault accessible"
                    '''
                }
            }
        }
    }
}
```

> `vaultCredentialId` is `ID` value provided while creating a credential.