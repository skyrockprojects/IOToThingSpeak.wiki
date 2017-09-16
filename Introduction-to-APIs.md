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


