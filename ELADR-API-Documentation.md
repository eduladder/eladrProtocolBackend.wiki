## Check Server Status
   
   **_GET Request:_** <a href="http://localhost:8000/eladr">**http://localhost:8000/eladr**</a></br>

   **Description:** Check if the server is up and running. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/199097216-bc901272-623c-4697-86a0-095ab2f405a8.png)
   <br/>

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

   **_GET Request:_** <a href="http://localhost:8000/addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest">**http://localhost:8000/evaluvate/wallet_address_here**</a></br>

   **Description:** Validate whether a certain address owns any token. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198363998-34655d35-a55a-4397-acbf-8bf9e2b67a92.png)
   <br/>

   **Path Parameters:**
   ```sh
   Template  -->  /:address 
   Example   -->  /addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest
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
   ![image](https://user-images.githubusercontent.com/100613640/199096010-942407dd-a73b-4501-9568-7487da2a8cfb.png)
   <br/>

   **Request Body JSON:**

   ```sh
   {
    "name":"moonman",
    "description":"gif-0",
    "wallet":"addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest",
    "fileHash":"QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR"
   }
   ```

   **Response JSON:**

   ```sh
   https://gateway.ipfs.io/ipfs/QmTwUQCSZQc7ptD9eQRowK38T8kTBxfLmvWonCBcnbWgsd
   ```

   <br/>

## Fetch Metadata
   
   **_GET Request:_** <a href="http://localhost:8000/meta/QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR">**http://localhost:8000/meta/metadata_hash_here**</a></br>

   **Description:** Fetch metadata by CID hash from IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/199096400-d9154d74-a922-4eb9-81ca-9521e06dbc45.png)
   <br/>

   **Path Parameters:**

   ```sh
   Template  -->  /:hash
   Example   -->  /QmTwUQCSZQc7ptD9eQRowK38T8kTBxfLmvWonCBcnbWgsd
   ```

   **Response JSON:**

   ```sh
   {
    "name":"moonman",
    "description":"gif-0",
    "wallet":"addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest",
    "fileHash":"QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR"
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

   **_GET Request:_** <a href="http://localhost:8000/file/QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR">**http://localhost:8000/file/file_hash_here**</a></br>

   **Description:** Fetch media file by CID hash from IPFS. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198364503-b9f9e8a5-2435-41d7-bb82-5cc9aba4b08d.png)
   <br/>

   **Path Parameters:**

   ```sh
   Template  -->  /:hash
   Example   -->  /QmNu7czQQpmVjKtxGZFVBjN2rcmg9eC9HvpMfGU4Z2fVtR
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

   **_GET Request:_** <a href="http://localhost:8000/database/4">**http://localhost:8000/database/record_id**</a></br>

   **Description:** Fetch details from database by id. <br/>

   **Postman Screenshot:** <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198367011-7f70a2ad-b922-4646-ba24-2cddeb2b54cb.png)
   <br/>

   **Path Parameters:**

   ```sh
   Template  -->  /:id
   Example   -->  /3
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
    }, 
    ...
   ]
   ```

   <br/>

## Search Term

   **_POST Request:_** <a href="http://localhost:8000/search/QmYY1AkuDCV2C7EPN3vggRJqSFzt7sApS9PJPoXbgAzeNv">**http://localhost:8000/search/search_term_here**</a></br>

   **Description:** Search records from the database by video hash, title or description, and sort the responses by frequency of search term in them. <br/>

   **Postman Screenshots:** <br/>

   *Search By Title or Description:* <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198699903-8f178241-942e-4765-b386-980929c8c84a.png)
     <br/>

   *Search By Video Hash:* <br/>
   ![image](https://user-images.githubusercontent.com/100613640/198700305-12bfde95-8ba0-44ad-8a25-080c6f2a3651.png)
     <br/>

   **Path Parameters:**

   ```sh
   Template  -->  /:searchTerm
   Example   -->  /QmYY1AkuDCV2C7EPN3vggRJqSFzt7sApS9PJPoXbgAzeNv
                  /Genesis
                  /GIF
   ```


   **Response JSON:**
   ```sh
   [
    {
        "id": 3,
        "hashvideo": "vidHash",
        "hashmeta": "QmSV7kCj",
        "wallet": "addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest",
        "title": "old old old",
        "description": "very new new",
        "myDate": "2022-10-29T06:03:33.000Z",
        "createdAt": "2022-10-29T06:03:33.000Z",
        "updatedAt": "2022-10-29T06:03:33.000Z",
        "score": 5.657784907242558e-9
    },
    {
        "id": 2,
        "hashvideo": "vidHash",
        "hashmeta": "QmSV7kCj",
        "wallet": "addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest",
        "title": "old old",
        "description": "very new new",
        "myDate": "2022-10-29T06:03:29.000Z",
        "createdAt": "2022-10-29T06:03:29.000Z",
        "updatedAt": "2022-10-29T06:03:29.000Z",
        "score": 3.771856604828372e-9
    },
    {
        "id": 1,
        "hashvideo": "vidHash",
        "hashmeta": "QmSV7kCj",
        "wallet": "addr1qxz5kymdh0j49emj5dzjpv7mdnacdzvmahefadsp3rkypkll54hl9gsny78lpvlvc2ktx6ww3zhysuja7p3fyzs0zjzq4dxest",
        "title": "old",
        "description": "very new new",
        "myDate": "2022-10-29T06:03:22.000Z",
        "createdAt": "2022-10-29T06:03:22.000Z",
        "updatedAt": "2022-10-29T06:03:22.000Z",
        "score": 1.885928302414186e-9
    }
   ]
   ```

   <br/>
   