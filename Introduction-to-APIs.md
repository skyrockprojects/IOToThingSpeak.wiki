### 1. An analogy
To explain what an API is, we will use an analogy.

You want to buy a new phone. There are two ways to buy it:

1. You go to the factory, buy all the parts, assemble them together.
2. You go to a shop and buy the phone. You don’t care how the phone was assembled or who assembled it.

Which one do you think is more systematic? Hope you came to the same conclusion as us: option #2 is not just easier but also safer (for the factory).

**Discuss**: Why is option 2 safer for the factory?

In point number two of the above example, the shop is analogous to `interface`. Your request to buy a new phone (“I want to buy a new phone” etc) is analogous to `API request`.

---

### 2. Types of requests: `GET` and `POST`
Now suppose the shop not just sells but also buys phones. 

You go to the shop to “request” to “get” a new phone: GET request
You go to the shop to “request” to “sell” or “post” a new phone: POST request

Let’s say if you don’t ask for a specific type of phone, the shop sells a “default” phone. 

**GET request without parameters**: you get the default phone/information (“give me what you have”)

**GET request without parameters**: you get the phone with specified parameters (“give me phones with dual SIM and 5.5 inch screen”)

With POST request, you always need to specify what you are going to post (or sell, in this example).

---

### 3. Response from an API request
When you want to buy (aka `GET`) or sell (aka `POST`) your phone at a shop (aka `interface`), what do get in return?

**GET request**: You get what you asked for. In this example, it is a mobile phone.

**POST request**: You get a message specifying whether or not your request was successful. In this example, you get a nod or an "okay, no problem" from the shop owner.

How does this response look like in actual response to an API request? The response has a **header** and a **body**. These parts contain information like whether or not the API request was successful and other data, mostly in form of a JSON object.

---

### 4. Actual examples of API requests

#### What you will need
Postman: https://www.getpostman.com/

We will send some API requests to this link: https://jsonplaceholder.typicode.com and take a look at what we get as a response:

#### 4.1 GET requests:

**Request URL**: https://jsonplaceholder.typicode.com/posts

**What are you asking for**: All posts

**How to you send it**: Provide the following information in POSTMAN software:

Request type: GET<br>
Request URL: https://jsonplaceholder.typicode.com/posts<br>
This is what it should look like:<br>
![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/get_request_1.png)

Hit send. You just sent a GET request.

**What you get**: You get all posts in the form of a JSON object. Don't worry if you don't know what a JSON object is. We will deal with it later. This is a sample response:
```javascript
[
    {
        "userId": 1,
        "id": 1,
        "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
        "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
    },
    {
        "userId": 1,
        "id": 2,
        "title": "qui est esse",
        "body": "est rerum tempore vitae\nsequi sint nihil reprehenderit dolor beatae ea dolores neque\nfugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis\nqui aperiam non debitis possimus qui neque nisi nulla"
    },
```

#### 4.1.1 GET request for a specific article

**Request URL**: https://jsonplaceholder.typicode.com/posts/1

**What are you asking for**: One particular post

This is what it should look like:<br>
![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/get_request_2.png)

**Response**: You only get the contents of that particular article:

```javascript
{
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
}
```

#### 4.1.2 GET request with parameters

Suppose you want to get all posts of from a particular user (say with userId = 5). 