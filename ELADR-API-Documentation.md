## Check Server Status
   
   **_GET Request:_** <a href="http://localhost:8000/eladr">**http://localhost:8000/eladr**</a></br>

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

## Validate Token

   **_GET Request:_** <a href="http://localhost:8000/evaluvate?address=addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest">**http://localhost:8000/evaluvate?address=wallet_address_here**</a></br>

   **Description:** Validate whether the token exists. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/197275420-32b1d4b3-da19-4789-91c2-d7b39c1ec344.png)
   <br/>

   **Query Parameters:**
   ```sh
   "address":"addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest"
   ```

   **Response JSON:**

   ```sh
   [
    {
        "policy": "2d420236ffaada336c21e3f4520b799f6e246d8618f2fc89a4907da6",
        "name": "EduladderToken",
        "fingerPrint": "asset1ny2ehvl20cp5y7mmn5qq332sgdncdmsgrcqlwh",
        "balance": "11,342.136042"
    },
    {
        "policy": "",
        "name": "",
        "fingerPrint": "",
        "balance": ""
    }
   ]
   ```

   <br/>


## Post Metadata

   **_POST Request:_** <a href="http://localhost:8000/meta">**http://localhost:8000/meta**</a></br>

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

## Fetch Metadata
   
   **_GET Request:_** <a href="http://localhost:8000/meta?hash=QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR">**http://localhost:8000/meta?hash=metadata_hash_here**</a></br>

   **Description:** Fetch metadata by CID hash from IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198300347-5321ab01-c503-4d98-ae08-f21118b40adc.png)
   <br/>

   **Query Parameters:**

   ```sh
   "hash":"QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR"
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

## Upload File

   **_POST Request:_** <a href="http://localhost:8000/meta">**http://localhost:8000/meta**</a></br>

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

## Fetch Uploaded File

   **_GET Request:_** <a href="http://localhost:8000/file?hash=QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR">**http://localhost:8000/file?hash=file_hash_here**</a></br>

   **Description:** Fetch media file by CID hash from IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198300613-8d693215-8b71-49da-9587-12a02beb4167.png)
   <br/>

   **Query Parameters:**

   ```sh
   "hash":"QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR"
   ```

   **Response JSON:**

   ```sh
   https://gateway.ipfs.io/ipfs/QmbFMke1KXqnYyBBWxB74N4c5SBnJMVAiMNRcGu6x1AwQH
   ```

   <br/>

## Post To Database

   **_POST Request:_** <a href="http://localhost:8000/database">**http://localhost:8000/database**</a></br>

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

## Fetch From Database

   **_GET Request:_** <a href="http://localhost:8000/database?id=4">**http://localhost:8000/database?id=record_id**</a></br>

   **Description:** Fetch details from database by id. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198301025-46d536ba-c64d-4229-966b-55c0bd9bb5a0.png)
   <br/>

   **Query Parameters:**

   ```sh
   "id":"3"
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

## Fetch All Database Records

   **_GET Request:_** <a href="http://localhost:8000/files">**http://localhost:8000/files**</a></br>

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

## Search Term

   **_POST Request:_** <a href="http://localhost:8000/search?searchTerm=QmYY1AkuDCV2C7EPN3vggRJqSFzt7sApS9PJPoXbgAzeNv">**http://localhost:8000/search?searchTerm=video_hash**</a></br>

   **Description:** Search records from the database by video hash. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198302708-d427f5a9-ff95-48db-8103-c7575a2190a3.png)
   <br/>

   **Query Parameters:**

   ```sh
   "searchTerm": "QmYY1AkuDCV2C7EPN3vggRJqSFzt7sApS9PJPoXbgAzeNv"
   ```


   **Response JSON:**
   ```sh
   [
    {
        "id": 4,
        "hashvideo": "QmYY1AkuDCV2C7EPN3vggRJqSFzt7sApS9PJPoXbgAzeNv",
        "hashmeta": "QmSrBa39RMxDxgSh4rQvkw88UWVkbJDoAvuvGPp8FdHSUN",
        "wallet": "addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest",
        "title": "vid-0",
        "description": "genesis video",
        "myDate": "2022-10-23T09:10:46.000Z",
        "createdAt": "2022-10-23T09:10:46.000Z",
        "updatedAt": "2022-10-23T09:10:46.000Z"
    }
   ]
   ```

   <br/>
   