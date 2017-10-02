### What are we building

We will create a platform which can display pulse rate of any student. This platform can be useful for doctors or medical centers.

---

### Why are we are building it

A set of mock APIs which can be used for creating a fast prototype of an app that fetches data using a APIs.

Suppose you are an iOS, Android or frontend app developer who wants to build a prototype of an app or a web page. The app or web page gets some of its data from an API. 

__Question__: Will you wait for someone to build all the APIs which you need to use and then proceed to building your prototype?

No! That is not a very efficient process. Remember, when you are calling APIs, you don't care how the API fetches the data to you. That means, for the purpose of building a prototype, you can create mock APIs with mock data. Once your prototype is complete, you just need to replace the mock APIs with real ones. 

In this wiki, we will learn how to create mock APIs. We will use an `npm` module called `json-server`.

---

### Installing `json-server` and creating files

Make sure you have `node.js` installed on your system.

1. Install `json-server`
```
npm install -g json-server
```

2. Create a new directory to store mock data. 
```
mkdir skyrock-mock-apis
cd skyrock-mock-apis
```

3. Create a new `.json` file and add some (mock) data to it. Note that the data should be in form of a [json object](https://www.w3schools.com/js/js_json_objects.asp). We will call this file `pulse.json`.
```
{
  "persons": [
    { "id": 1, "first_name": "Ethan", "pulse_rate": "78",  "phone": "123-321-1234" },
    { "id": 1, "first_name": "Mylo", "pulse_rate": "65",  "phone": "234-432-2345" },
    { "id": 1, "first_name": "Ryan", "pulse_rate": "81",  "phone": "345-543-3456" }
  ]
}
```

4. Set up the server
```
json-server pulse.json
```

---

### Calling APIs using Postman

If everything goes well, `json-server` should set up a server at `http://localhost:3000/`. Let's open POSTMAN and call the following APIs:

#### API to get all persons

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_get_persons.png)

#### API to get person with ID 1

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_get_persons_1.png)

#### API to add a new person - POST request

For a POST request, we need to:

* send the server what we need to post (in this case, it is the details of the new person): this is done in BODY of the POST request.
* tell the format of content in BODY: this is done in HEADER of the POST request.

__Body of POST request__:

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_post_body.png)

__Header of POST request__:

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_post_header.png)

Now if you send a GET request to fetch all persons, you should see not three but four persons:

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_post_result.png)

#### API to modify an existing entry - PUT request

Let's modify the `pulse_rate` of person with id 4 to 64. Again, we need to set the header and body of the request like so:

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_put_header.png)

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_put_body.png)

Now if you send a GET request to fetch all persons, you should see the corrected pulse rate for person with id 4:

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_put_result.png)

#### API to remove an entry - DELETE request

Let's remove the fourth entry. This can be done by sending a DELETE request to the address of the above person only!

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_delete.png)

![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/json-server_delete_result.png)

---

### Sending advanced GET requests

#### Searching by name
Get all persons with first_name Ethan.

Add the string `?first_name=Ethan` to the enter of URL to get a list of all persons.
__Request URL__: http://localhost:3000/persons?first_name=Ethan

__Result__:
```json
[
    {
        "id": 1,
        "first_name": "Ethan",
        "pulse_rate": "78",
        "phone": "123-321-1234"
    }
]
```

Get all persons named Ethan or Mylo.

Add the string `?first_name=Ethan&first_name=Mylo` to the enter of URL to get a list of all persons.
__Request URL__: http://localhost:3000/persons?first_name=Ethan&first_name=Mylo

__Result__:
```json
[
    {
        "id": 1,
        "first_name": "Ethan",
        "pulse_rate": "78",
        "phone": "123-321-1234"
    },
    {
        "id": 2,
        "first_name": "Mylo",
        "pulse_rate": "65",
        "phone": "234-432-2345"
    }
]
```

Get all persons with pulse_rate greater than 70.

Add `_gte` to the parameter you want to filter results on. In this case, you want to filter results based on `pulse_rate`. Hence, you will write `pulse_rate_gte` like so:

__Request URL__: http://localhost:3000/persons?pulse_rate_gte=70

__Result__:
```json
[
    {
        "id": 1,
        "first_name": "Ethan",
        "pulse_rate": "78",
        "phone": "123-321-1234"
    },
    {
        "id": 3,
        "first_name": "Ryan",
        "pulse_rate": "81",
        "phone": "345-543-3456"
    }
]
```