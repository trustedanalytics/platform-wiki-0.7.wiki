Kerberos Authentication
=======================

Kerberos broker delivers basic configuration, which is needed to authenticate with Kerberos. Also for TAP platform, you should authenticate with Kerberos using your JWT Token from Cloud Foundry. After obtain ticket based on JWT Token, you will act on Hadoop site as Cloud Foundry user with proper permissions.

You are able to determine Hadoop authentication method by: 
* property in Kerberos broker credentials (like below)
* property in core-site.xml: **hadoop.security.authentication=kerberos (or simple)**

## Kerberos broker configuration

Creating and binding service instance of kerberos type:

```
cf cs kerberos shared kerberos-instance
cf bs <app> kerberos-instance
```

After that, in application environment you could find section for Kerberos:

```
"VCAP_SERVICES": {
  "kerberos": [
   {
    "credentials": {
     "enabled": true,
     "kcacert": "<encoded cacert",
     "kdc": "cdh-manager-0.node.trustedanalytics.consul",
     "kpassword": "cf1",
     "krealm": "CLOUDERA",
     "kuser": "cf"
    },
    "label": "kerberos",
    "name": "kerberos-instance",
    "plan": "shared",
    "tags": [
     "kerberos"
    ]
   }
  ],
```

Properties:
* enabled - This flag determines authetnication method, Kerberos based or Simple (without Kerberos)
* kcacert - Encoded certificate for KDC pkinit mechanism to obtain tgt ticket using JWT token
* kdc - Key Distribution Center address
* krealm - Kerberos Realm
* kuser - Technical system user (DEPRECATED)
* kpassword - Password for technical user (DEPRECATED)

## Authentication for Java projects 
[Hadoop Utils project](https://github.com/trustedanalytics/Hadoop-utils)

Kerberos login manager allows to login with methods:

```
//Getting config properties values 
String kdc = krbConf.getProperty(Property.KRB_KDC).get();
String realm = krbConf.getProperty(Property.KRB_REALM).get();

//Login in hadoop for authorized operating on HDFS
KrbLoginManager loginManager = KrbLoginManagerFactory.getInstance()
                .getKrbLoginManagerInstance(kdc, realm);
```

Recomended method for authetnication with Kerberos on TAP. Using token, your application will actions as your Cloud Foundry user in Haddop.
* JWT Token: loginWithKeyTab(String user, String path)
```
String user = krbConf.getProperty(Property.USER).get();
loginManager.loginInHadoop(loginManager.loginWithKeyTab(user, pathToFile), 
                           hdfsConf.asHadoopConfiguration());
```

Methods only for system users:
* Keytab file: loginWithJWTtoken(JwtToken jwtToken)
```
TapOauthToken jwtToken = new TapOauthToken(tokenString)
loginManager.loginInHadoop(loginManager.loginWithJWTtoken(jwtToken), 
                           hdfsConf.asHadoopConfiguration());
```

* Credentials: loginWithCredentials(String user, char[] password)
```
String user = krbConf.getProperty(Property.USER).get();
String pass = krbConf.getProperty(Property.PASSWORD).get();
loginManager.loginInHadoop(loginManager.loginWithCredentials(user, pass.toCharArray()), 
                           hdfsConf.asHadoopConfiguration());
```
