# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name: SOK KIMHENG**
- **Student ID: e20221601**
- **Learner Lab user name: SOK_KIMHENG**
- **Date completed: 12/12/2026**

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.
3. What does a mapping template do? Use your GET template as the example: where does each value come from?
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

# Cloud Lab 7 — Questions and Answers

### 1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

DynamoDB uses a **composite primary key** consisting of a partition key (`Name`) and a sort key (`Color`). Therefore, `Apple / Red` and `Apple / Green` are different items because their `Color` values are different. Both items can exist in the same table.

### 2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

API Gateway uses HTTP `POST` to send requests to DynamoDB because DynamoDB service operations, such as `GetItem` and `PutItem`, use POST requests. The API's GET method still performs a read operation; POST is simply the HTTP method used for the AWS service integration.

### 3. What does a mapping template do? Use your GET template as the example: where does each value come from?

A mapping template transforms the incoming API request into the JSON format that DynamoDB expects.

In the GET template:

- `TableName` comes from the fixed value `Fruits`.
- `Name` comes from the `{name}` path parameter using `$input.params('name')`.
- `Color` comes from the `color` query parameter using `$input.params('color')`.
- `"S"` specifies that both key values are strings.

The template creates the request payload for DynamoDB's `GetItem` operation.

### 4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

The API returned a **400 Bad Request** because the `color` query parameter is required in the Method Request configuration. Without it, API Gateway rejects the request before sending it to DynamoDB.

### 5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

- **Advantage:** It reduces infrastructure and maintenance because there is no server or Lambda function to manage. API Gateway communicates directly with DynamoDB.
- **Limit:** It provides less flexibility for custom business logic because there is no backend application layer to handle complex processing before accessing DynamoDB.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
