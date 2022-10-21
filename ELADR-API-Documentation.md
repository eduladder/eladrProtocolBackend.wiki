## **_GET Request:_** <a href="http://localhost:8000/eladr">**http://localhost:8000/eladr**</a></br>

   **Description:** Check if the server is up and running. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197250988-aa0ff5d3-b859-4e14-a42f-1829bb5b1da6.png)<br/>

   **Response JSON:**

   ```sh
   {
    "ipfsStatus": {},
    "eladrPrice": "",
    "totalVolume": "",
    "marketCap:": ""
   }
   ```
   <br/>

## **_GET Request:_** <a href="http://localhost:8000/evaluvate">**http://localhost:8000/evaluvate**</a></br>

   **Description:** Validate whether the token exists. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197252303-b65fe913-76b3-40e2-857c-5bd8f7ce5bed.png)
   <br/>

   **Response JSON:**

   ```sh
   [
    {
        "policy": "",
        "name": "",
        "fingerPrint": "",
        "balance": ""
    }
   ]
   ```

   <br/>


## **_POST Request:_** <a href="http://localhost:8000/meta">**http://localhost:8000/meta**</a></br>

   **Description:** Post metadata to IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197253322-cf4c84f1-79e9-4195-806b-e59dc4d89321.png)
   <br/>

   **Request Body JSON:**

   ```sh
   {
    "name":"postmon",
    "description":"s",
    "wallet":"addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest"
   }
   ```

   **Response JSON:**

   ```sh
   https://gateway.ipfs.io/ipfs/QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR
   ```

   <br/>

## **_GET Request:_** <a href="http://localhost:8000/meta">**http://localhost:8000/meta**</a></br>

   **Description:** Fetch metadata by CID hash from IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197255622-e7812f28-4e0d-4801-bfd4-068e5c602aac.png)
   <br/>

   **Request Body JSON:**

   ```sh
   {
    "hash":"QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR"
   }
   ```

   **Response JSON:**

   ```sh
   {
    "name":"postmon",
    "description":"s",
    "wallet":"addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest"
   }
   ```

   <br/>

## **_POST Request:_** <a href="http://localhost:8000/meta">**http://localhost:8000/meta**</a></br>

   <a href="http://localhost:8000/file">**http://localhost:8000/file**</a></br>

   **Description:** Upload media file IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197257193-f7b637b6-4b1d-4bce-a720-81206fba6362.png)
   <br/>

   **Request Form Data:**<br/>
   ![image](https://user-images.githubusercontent.com/100613640/197257882-9a8b160f-8538-461a-8fed-dd9171adb97e.png)
   <br/>

   **Response JSON:**

   ```sh
   https://gateway.ipfs.io/ipfs/QmbFMke1KXqnYyBBWxB74N4c5SBnJMVAiMNRcGu6x1AwQH
   ```

   <br/>

## **_GET Request:_** <a href="http://localhost:8000/file">**http://localhost:8000/file**</a></br>

   **Description:** Fetch media file by CID hash from IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197258553-3f2b0ddf-cdcf-4746-a77f-1ff3e1b9d3ab.png)
   <br/>

   **Request Body JSON:**

   ```sh
   {
    "hash":"QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR"
   }
   ```

   **Response JSON:**

   ```sh
   https://gateway.ipfs.io/ipfs/QmbFMke1KXqnYyBBWxB74N4c5SBnJMVAiMNRcGu6x1AwQH
   ```

   <br/>

## **_POST Request:_** <a href="http://localhost:8000/database">**http://localhost:8000/database**</a></br>

   **Description:** Post metadata hash and other details to database. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197259460-308fb56c-5472-4ac8-aae9-fd887a01760e.png)
   <br/>

   **Request Body JSON:**<br/>

   ```sh
   {
    "vidHash":"video",
    "metaHash":"meta",
    "wallet":"wallet",
    "title":"title",
    "description":"description"
   }
   ```

   **Response JSON:**

   ```sh
   {
    "myDate": "2022-10-21T14:09:25.974Z",
    "id": 1,
    "hashvideo": "video",
    "hashmeta": "meta",
    "wallet": "wallet",
    "title": "title",
    "description": "description",
    "updatedAt": "2022-10-21T14:09:25.978Z",
    "createdAt": "2022-10-21T14:09:25.978Z"
   }
   ```

   <br/>

## **_GET Request:_** <a href="http://localhost:8000/database">**http://localhost:8000/database**</a></br>

   **Description:** Fetch details from database by id. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197260081-93243556-51c4-4820-b4b8-f71e09b4e758.png)
   <br/>

   **Request Body JSON:**

   ```sh
   {
    "id":"1"
   }
   ```

   **Response JSON:**

   ```sh
   {
    "id": 1,
    "hashvideo": "video",
    "hashmeta": "meta",
    "wallet": "wallet",
    "title": "title",
    "description": "description",
    "myDate": "2022-10-21T14:09:25.000Z",
    "createdAt": "2022-10-21T14:09:25.000Z",
    "updatedAt": "2022-10-21T14:09:25.000Z"
   }
   ```

   <br/>

## **_GET Request:_** <a href="http://localhost:8000/files">**http://localhost:8000/files**</a></br>

   **Description:** Fetch all records from database. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197260687-d3586689-d251-4c33-abd2-127859a67cbd.png)
   <br/>

   **Response JSON:**

   ```sh
   [
    {
        "id": 1,
        "hashvideo": "video",
        "hashmeta": "meta",
        "wallet": "wallet",
        "title": "title",
        "description": "description",
        "myDate": "2022-10-21T14:09:25.000Z",
        "createdAt": "2022-10-21T14:09:25.000Z",
        "updatedAt": "2022-10-21T14:09:25.000Z"
    },
    {
        "id": 2,
        "hashvideo": "video901283",
        "hashmeta": "meta132123",
        "wallet": "wallet123123",
        "title": "title1",
        "description": "description1",
        "myDate": "2022-10-21T18:03:02.000Z",
        "createdAt": "2022-10-21T18:03:02.000Z",
        "updatedAt": "2022-10-21T18:03:02.000Z"
    }, ...
   ]
   ```

   <br/>

## **_GET Request:_** <a href="http://localhost:8000/search">**http://localhost:8000/search**</a></br>

   **Description:** Search term. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197261644-b6782a92-1cd0-4c41-b25d-225e184fb0a9.png)
   <br/>

   **Request Body JSON:**

   ```sh
   {
   "query": "abcd"
   }
   ```

   **Response JSON:**

   ```sh
   <!DOCTYPE html>
   <html lang="en">

   <head>
       <meta charset="utf-8">
   <title>Error</title>
   </head>

   <body>
   <pre>Cannot GET /search</pre>
   </body>

   </html>
   ```

   <br/>
   