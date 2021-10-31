# overview
- GO libraries to develop micro services
### Microservice Architect
![Microservice Architect](https://camo.githubusercontent.com/368cfac1508618ab027885ebfb3df1d4eee4d93445352de354162b7806892aa5/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a3045744f716c524b69456836544f536a6764636766772e706e67)
### Libraries of core-go
![Collection of libraries of core-go](https://camo.githubusercontent.com/a7ef78cfca52e23f9484a56432be01a37fb7744995f05a5910b5554b1838e208/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a78684574357079776e6c67747348594b4b76635f64512e706e67)

## Databases
- SQL
- Mongo
- Casandra
- Dynamodb
- Firestore
- Elasticsearch

## Storage
![storage](https://camo.githubusercontent.com/5f7b19bd0bc82451fa2a3c8b696715560d67f091b1597aaf3a3c644e82bd6e19/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a68657750665f4f61646b766f31674454696d6a5949512e706e67)
- Samples are at (go-storage)[https://github.com/project-samples/go-storage] and [go-uploads](https://github.com/project-samples/go-upload)

## Minimize effort for cross-cutting concerns
### Security
- Identity and Access Management: Authorization at middleware, support http ([mux](https://github.com/gorilla/mux), [chi](https://github.com/go-chi/chi)), [gin](https://github.com/gin-gonic/gin), [echo](https://github.com/labstack/echo)
- Crypto
- JWT

### Validator
Check required, email, url, min, max, country code, phone number, regular expression... 

### Logging
Standardize API for logging, support 2 libraries:
- [logrus](https://github.com/sirupsen/logrus)
- [zap](go.uber.org/zap)

### Request Tracing
- [middleware](https://github.com/core-go/middleware): Log request and response at http middleware, allow to configure dynamic field names
- [client](https://github.com/core-go/client): Log request and response at http client, allow to configure dynamic field names

### Caching
#### Memory Cache
- Time To Live: automatically clean up the expired objects in the memory cache
- Maximum size: When the memory exceeds the max size (which is configurable), it automatically remove the oldest object.
#### Redis
Support 2 libraries
- [go-redis](https://github.com/go-redis/redis)
- [redigo](https://github.com/garyburd/redigo)

### Audit Log
Support for CRUD, search (not required in every application)

### Search
- Generate the model by URL
- Paging
- Sort
#### Build a dynamic query for these providers
- SQL
- Mongo
- Dynamodb
- Firestore
- Elasticsearch

## Communication
### Email
![Email](https://camo.githubusercontent.com/1a239ae784d3f8c33517b2b4b0860f6e438432c6589191072ae773204918fc39/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a374a46344f47397a427973754a71724f4958324a76672e706e67)
- Build some standard interfaces, which can be shared by multiple providers: SMTP and Sendgrid
- The sample is (go-authentication)[https://github.com/project-samples/go-authentication]

### Message Queue
![Message Queue](https://camo.githubusercontent.com/25ff46695aa80731f9814cff5036e38f65597cf76fd0cb93a1425745184a807a/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a355049763841616a34673031585050466169433059412e706e67)
#### The samples are [go-subscription](https://github.com/project-samples/go-subscription) and [go-batch-subscription](https://github.com/project-samples/go-batch-subscription)
#### Support these providers
- Amazon Simple Queue Service (SQS) at [sqs](https://github.com/core-go/mq/tree/main/sqs)
- Google Cloud Pub/Sub at [pubsub](https://github.com/core-go/mq/tree/main/pubsub)
- Kafka: at [segmentio/kafka-go](https://github.com/core-go/mq/tree/main/kafka), [Shopify/sarama](https://github.com/core-go/mq/tree/main/sarama) and [confluent](https://github.com/confluentinc/confluent-kafka-go)
- NATS at [nats](https://github.com/core-go/mq/tree/main/nats)
- Active MQ at [amq](https://github.com/core-go/mq/tree/main/amq)
- RabbitMQ at [rabbitmq](https://github.com/core-go/mq/tree/main/rabbitmq)
- IBM MQ at [ibm-mq](https://github.com/core-go/mq/tree/main/ibm-mq)

#### Support 2 reusable business flows
- Consume message and handle one by one
- Consume message and handle by batch

## Reusable business components
![Reusable business components](https://cdn-images-1.medium.com/max/800/1*HMA40efl_418oyPfuAB7Qg.png)
- The sample is [go-authentication](https://github.com/project-samples/go-authentication)

### authentication
![Authentication](https://cdn-images-1.medium.com/max/800/1*VPO42aYjslmRI7BLciyjwA.png)
- authenticator
- ldap authenticator
- 2 factor authentication
#### database for authentication
- sql (PosgreSQL, Oracle, MySQL, SQL Server, Sqlite)
- mongo
- casandra
- dynamodb
- firestore
- elasticsearch (as showcase)
### oauth2
![oauth2](https://cdn-images-1.medium.com/max/800/1*KaZdCB9gZgE5ldeCYzv84A.png)
- google
- facebook
- linked in
- twitter
- microsoft
- dropbox
- amazon
#### database
This library especially supports repository for these databases: 
- sql (PosgreSQL, Oracle, MySQL, SQL Server, Sqlite)
- mongo
- casandra
- dynamodb
- firestore
### sign up
![sign up](https://cdn-images-1.medium.com/max/800/1*sXjOCbeC9yjXnhN2glpiPg.png)
- Support to sign up with 2 rules: sign up with password, or sign up without password
#### sign up with password:
- sign up with password
- verify account (without password)
#### sign up without password:
- sign up without password
- verify account (require to input password)
### password
![password](https://cdn-images-1.medium.com/max/800/1*QJ4J3PkksMiXogQ9eFAABA.png)
- forgot password
- change password (also support change password 2 factors)
- reset password
#### database
This library especially supports repository for these databases: 
- sql (PosgreSQL, Oracle, MySQL, SQL Server, Sqlite)
- mongo
- casandra
- dynamodb
- firestore
