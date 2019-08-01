This page contains the documentation for the WebDispatcher.lua script. The script is a wrapper for doing HTTP-requests towards the 132nd web-server (or, depending on how you configure the globals, any other compatible web API).

The WebDispatcher-class exposes a set of functions aimed to ease communication with a RESTful webserver. The documentation for the endpoints themselves are not covered in this document.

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

- **Args**
  `url [string] - The path to the endpoint. Will use the global _URL value if omitted`
  `eventID [number] - The event's ID. Will use the global _EventID value if omitted`

- **Returns**
  _A new WebDispatcher Object_

- **Example**

```LUA
  WD = WebDispatcher:new()
  WD:addTask("AI", "someDesc", {x = 1, y = 2, z = 3})
```

### WebDispatcher:test()

- **Args**
  `none`

- **Returns**
  _Nothing - Outputs the response body to dcs.log_

- **Example**

```LUA
  WebDispatcher:test()
```
