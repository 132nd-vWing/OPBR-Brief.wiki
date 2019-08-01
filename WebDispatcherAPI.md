This page contains the documentation for the WebDispatcher.lua script. The script is a wrapper for doing HTTP-requests towards the 132nd web-server (or, depending on how you configure the globals, any other compatible web API).

The WebDispatcher-class exposes a set of functions aimed to ease communication with a RESTful webserver. The documentation for the endpoints themselves are not covered in this document.

## **Table of Contents:**
- [**Table of Contents:**](#table-of-contents)
- [**Installation:**](#installation)
- [**Setup:**](#setup)
- [**Functions:**](#functions)
  - [WebDispatcher:new(url as String, eventID as Number)](#webdispatchernewurl-as-string-eventid-as-number)
  - [WebDispatcher:test()](#webdispatchertest)
  - [WebDispatcher:post(path as String, payload as Table)](#webdispatcherpostpath-as-string-payload-as-table)
  - [WebDispatcher:get(path as String)](#webdispatchergetpath-as-string)

## **Installation:**

If you are using the script for anything other than OPBR, then please make sure to follow the steps in the _Setup_ section below

**Warning: Follow these steps closely!**

Because ED's implementation of LUA is a little bit... interesting, we are left with having to do a few workarounds unfortunatly:

1.  Add "mint={require=require}" to the top of your MissionScripting.lua file
2.  Make folders so that you can navigate to "C:\DCS World Open Beta\bin\lua\socket" folder
3.  Copy ALL files from "C:\DCS World Open Beta\LuaSocket" into the "socket" folder in step 2
4.  Move the files "socket.lua", "mime.lua" and "ltn12.lua" to "C:\DCS World Open Beta\bin\lua\"

_NOTE! YOU WILL HAVE TO REDO STEP 1 EVERY TIME YOU UPDATE DCS!_

## **Setup:**

Inside WebDispatcher.lua, at the very top - there is a GLOBALS section. These values need to match the values you require for your mission.

_\_URL:_
URL for your endpoints. This will be the default endpoint, but you will still be able to pass other paths to the functions if you want to retreive data from other servers.

_\_EventID:_
The EventID will be the event's id on the 132nd Webpage for this particular mission. This allows us to have warehouses and mission data stored for multiple missions at the time

## **Functions:**

### WebDispatcher:new(url as String, eventID as Number)

A function for creating a new WebDispatcher object. Making a new object is not required, but can be handy if you know you are going to be talking to multiple endpoints

- **Args**

  ```
  url [string] (optional) - The path to the endpoint. Will use the global _URL value if omitted
  eventID [number] (optional) - The event's ID. Will use the global _EventID value if omitted
  ```

- **Returns**
  _A new WebDispatcher Object_

- **Example**

  ```LUA
    defaultAPI =  WebDispatcher:new("http://132nd.webserver.com/api/v1", 0)
    SomeOtherAPI =  WebDispatcher:new("http://www.anotherAPI.com/api/v1")

    defaultAPI:addTask("AI", "someDesc", {x = 1, y = 2, z = 3})
    SomeOtherAPI:addTask("AI", "someDesc", {x = 1, y = 2, z = 3})
  ```

### WebDispatcher:test()

This is a simple function that polls a testing endpoint and just retrieves an answer back. Used for debugging purposes mostly.

- **Args**

  ```
  none
  ```

- **Returns**
  _Nothing - Outputs the response body to dcs.log_

- **Example**

  ```LUA
    WebDispatcher:test()
  ```

### WebDispatcher:post(path as String, payload as Table)

This is the main wrapper function for posting any data to a REST endpoint. It can be used on its own, but is also the basis for several wrapper functions, like WebDispatcher:addTask() etc.

- **Args**

  ```
  path [string] - The path to the endpoint you are posting to
  payload [table] - The data (lua-table) you want to post
  ```

- **Returns**
  
  ```
  code [number] - http response code from the api server. You want this to be a 200 to indicate that the request succeeded
  ```

- **Example**

  ```LUA
    local myTable = { msg: 'hello world'}

    local code = WebDispatcher:post('/test/foo', myTable)
    
    if(code == 200)
      print("It worked! ")
    end
  ```

### WebDispatcher:get(path as String)

This is the main wrapper function for getting any data to a REST endpoint.

- **Args**

  ```
  path [string] - The path to the endpoint you want to retrieve data from
  ```

- **Returns**
  
  ```
  response_body [table] - The data from the endpoint as a lua table
  code [number] - http response code from the api server. You want this to be a 200 to indicate that the request succeeded
  ```

- **Example**

  ```LUA
    local res, code = WebDispatcher:get('/test/foo')
    
    if(code == 200)
      print("It worked! Got Data:" .. table.concat(res)) -- "It worked! Got Data: {msg: "hello world}"
    end
  ```
