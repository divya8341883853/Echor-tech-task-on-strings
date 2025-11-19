# **Transform API – Echor Tech Task**

This project is a simple **Node.js Express API** built as part of the **Echor Tech assignment**.
The API exposes one endpoint that transforms a sentence by returning:

* Total word count
* List of unique words (case-insensitive)
* Reversed sentence

---

## **Endpoint**

### **POST** `/api/transform`

### **Request Body**

```json
{
  "sentence": "I love working with JavaScript and Node.js"
}
```

### **Response**

```json
{
  "word_count": 7,
  "unique_words": ["i", "love", "working", "with", "javascript", "and", "node.js"],
  "reversed_sentence": "Node.js and JavaScript with working love I"
}
```

---

## **Project Structure**

```
echor-tech-task/
│── index.js
│── package.json
│── README.md
```

---

## **Installation & Setup**

1. Clone the repository:

   ```
   git clone <your-repo-link>
   ```

2. Install dependencies:

   ```
   npm install
   ```

3. Start the server:

   ```
   npm start
   ```

Server will start at:

```
http://localhost:3000
```

---

## **Testing the API**

Use Postman, Thunder Client, or curl:

**URL**

```
POST http://localhost:3000/api/transform
```

**Body**

```json
{ "sentence": "I love working with JavaScript and Node.js" }
```

---

## **Technologies Used**

* Node.js
* Express.js


