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



