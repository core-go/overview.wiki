# overview
- GO libraries to develop micro services
### Microservice Architect
![Microservice Architect](https://camo.githubusercontent.com/368cfac1508618ab027885ebfb3df1d4eee4d93445352de354162b7806892aa5/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f3830302f312a3045744f716c524b69456836544f536a6764636766772e706e67)
### Libraries of core-go
![Collection of libraries of core-go](https://cdn-images-1.medium.com/max/800/1*xhEt5pywnlgtsHYKKvc_dQ.png)

## Databases
- SQL
- Mongo
- Casandra
- Dynamodb
- Firestore
- Elasticsearch

## Storage
![storage](https://cdn-images-1.medium.com/max/800/1*hewPf_Oadkvo1gDTimjYIQ.png)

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
![Email](https://cdn-images-1.medium.com/max/800/1*7JF4OG9zBysuJqrOIX2Jvg.png)
- Build some standard interfaces, which can be shared by multiple providers: SMTP and Sendgrid
- The sample is (here)(https://github.com/project-samples/go-authentication)

### Message Queue
![Message Queue](https://cdn-images-1.medium.com/max/800/1*5PIv8Aaj4g01XPPFaiC0YA.png)
#### The samples are [here](https://github.com/project-samples/go-subscription) and [here](https://github.com/project-samples/go-batch-subscription)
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
- The sample is [here](https://github.com/project-samples/go-authentication)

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

- Support to sign up with 2 rules: sign up with password, or sign up without password
#### sign up with password:
- sign up with password
- verify account (without password)
#### sign up without password:
- sign up without password
- verify account (require to input password)
### password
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
