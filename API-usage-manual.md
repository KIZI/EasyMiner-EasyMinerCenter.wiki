# EasyMinerCenter API - How to use it?

EasyMiner provides complex API for usage of almost all functionality implemented in all modules of the EasyMiner project.

The work using API is fully combinable with the work usign UI. 

## API Location
API is available on the URL {APPLICATION_URL}**/api**, where {APPLICATION_URL} is the location of EasyMinerCenter.

The API is documented using Swagger. 

### API KEY
For usage of the API, the **API KEY** is required. This key is unique for each user. You can find it in the graphical UI:
1. go to the {APPLICATION_URL}
2. log-in using your user account
3. click on the "user image" on the in the top right corner of the screen and use the link *Show my profile*
  * alternatively, you can go the site {APPLICATION_URL}**/em/user/details**
4. copy your API KEY  

The API key has to be included in all request sent to the API endpoint. It can be attachet in the GET param ```?apiKey={YOUR_API_KEY}``` or send in a header: ```Authorization: ApiKey {YOUR_API_KEY}```  

## Example usage of the API 
The following section presents a sample use of the API in Python.

### Upload data
EasyMiner supports data saved in a CSV file. Small files can be simply send in the POST request using this API. Big files can be uploaded using the UI or using the uploader in the module Easyminer-Data.

Once the data file is uploaded, it can be used for solving of more data mining tasks.

```python
# for upload, you have to send the CSV file and params "type" (with value limited), "separator" and "encoding", optionally, you can use also the params "enclosure", "escape" or "nullValue"  
headers = {"Accept":"application/json"}
files = {("file", open(CSV_FILE, 'rb'))}
r = requests.post(API_URL+'/datasources?separator=%2C&encoding=utf8&type=limited&apiKey='+API_KEY, files=files,headers=headers)
datasource_id= r.json()["id"]
```

