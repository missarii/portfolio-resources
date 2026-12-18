# EEI5376 -- Embedded Systems and IoT

## Lab 2: Edge--Fog--Cloud IoT System

**Academic Year:** 2025/2026\
**Programme:** BSc (Hons) Software Engineering\
**Institution:** The Open University of Sri Lanka

------------------------------------------------------------------------

## 1. Lab Aim

Implement an embedded system prototype using a microcontroller
development board and build an IoT system based on an **Edge--Fog--Cloud
architecture**.

## 2. System Overview

The system collects temperature and humidity readings from a DHT11
sensor connected to an ESP32. The ESP32 sends the readings to a
Raspberry Pi using WebSocket communication. The Raspberry Pi processes
the readings and forwards changed temperature data to a Django cloud
server using a REST API.

The cloud dashboard allows the user to select Manual or Auto mode. In
Manual mode, the user can switch the LED on or off. In Auto mode, the
Raspberry Pi compares the current temperature with a threshold and
controls the LED.

### Architecture

``` text
EDGE LAYER
ESP32 + DHT11 Sensor + LED
        |
        | WebSocket
        v
FOG LAYER
Raspberry Pi
  - WebSocket server
  - Flask server
        |
        | REST API (HTTP)
        v
CLOUD LAYER
Django server
  - REST API
  - Database
  - Web dashboard
```

### Communication flows

  -----------------------------------------------------------------------
  Direction               Communication           Purpose
  ----------------------- ----------------------- -----------------------
  ESP32 → Raspberry Pi    WebSocket               Send sensor readings

  Raspberry Pi → ESP32    WebSocket               Send LED control
                                                  commands

  Raspberry Pi → Django   REST API POST           Upload sensor data

  Dashboard → Raspberry   REST API PUT            Send Manual/Auto and
  Pi                                              LED commands
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Hardware and Software Requirements

### Hardware

-   ESP32 development board
-   DHT11 temperature and humidity sensor
-   LED
-   Suitable current-limiting resistor for the LED
-   Breadboard and jumper wires
-   Raspberry Pi
-   Wi-Fi network
-   USB cable for programming the ESP32

For Task 1, two Raspberry Pi devices are required. Task 2 uses one
Raspberry Pi and one ESP32.

### Software

-   Python 3
-   `websockets`
-   Flask
-   Flask-CORS
-   `requests`
-   Django
-   Django REST Framework
-   Arduino IDE
-   ESP32 board support for Arduino IDE
-   Arduino `WebSockets` library
-   Arduino `DHT sensor library`

------------------------------------------------------------------------

# Part A -- Task 1: WebSocket Server and Client on Two Raspberry Pi Devices

## 4. Objective

Create a WebSocket connection between two Raspberry Pi devices. One
Raspberry Pi acts as the server and the other acts as the client. The
client sends a message and the server replies.

## 5. Step 1 -- Connect Both Raspberry Pi Devices

1.  Connect both Raspberry Pi devices to the same Wi-Fi network.
2.  Open a terminal on each device.
3.  Check that Python 3 is installed:

``` bash
python3 --version
```

## 6. Step 2 -- Install the WebSocket Library

Run this command on both Raspberry Pi devices:

``` bash
pip3 install websockets
```

If the operating system prevents system-wide pip installation, create
and activate a virtual environment first:

``` bash
python3 -m venv venv
source venv/bin/activate
pip install websockets
```

## 7. Step 3 -- Find the Server Raspberry Pi IP Address

On Raspberry Pi 1, run:

``` bash
hostname -I
```

Record its IP address. The client will use this address to connect to
the server.

## 8. Step 4 -- Create the WebSocket Server

On Raspberry Pi 1, create a file named:

``` text
websocket_server.py
```

Add the following code:

``` python
import asyncio
import websockets

async def handle_client(websocket):
    print("Client connected")

    try:
        async for message in websocket:
            print(f"Received from client: {message}")

            response = f"Server received: {message}"
            await websocket.send(response)

    except websockets.exceptions.ConnectionClosed:
        print("Client disconnected")


async def main():
    async with websockets.serve(
        handle_client,
        "0.0.0.0",
        8765
    ):
        print("WebSocket server started on port 8765")
        await asyncio.Future()


asyncio.run(main())
```

Run the server:

``` bash
python3 websocket_server.py
```

The server should remain running and wait for client connections.

## 9. Step 5 -- Create the WebSocket Client

On Raspberry Pi 2, create:

``` text
websocket_client.py
```

Add the following code. Replace `SERVER_IP` with the IP address of
Raspberry Pi 1.

``` python
import asyncio
import websockets

async def connect_to_server():
    uri = "ws://SERVER_IP:8765"

    async with websockets.connect(uri) as websocket:
        print("Connected to server")

        message = "Hello from the client!"
        print(f"Sending to server: {message}")

        await websocket.send(message)

        response = await websocket.recv()
        print(f"Received from server: {response}")


asyncio.run(connect_to_server())
```

Run the client:

``` bash
python3 websocket_client.py
```

## 10. Step 6 -- Test the Connection

Check the terminal on both devices.

Expected result on Raspberry Pi 1:

``` text
WebSocket server started on port 8765
Client connected
Received from client: Hello from the client!
```

Expected result on Raspberry Pi 2:

``` text
Connected to server
Sending to server: Hello from the client!
Received from server: Server received: Hello from the client!
```

## 11. Challenge 01 -- Custom Server Responses

Modify the server so it responds according to the received message.

  Client request      Server response
  ------------------- -----------------------------
  `Hello Server!`     `Welcome Client!`
  `Ping`              `Pong`
  Any other message   `Unknown message {message}`

Replace the response section in the server handler with:

``` python
if message == "Hello Server!":
    response = "Welcome Client!"
elif message == "Ping":
    response = "Pong"
else:
    response = f"Unknown message {message}"

await websocket.send(response)
```

Test all three cases using the client.

------------------------------------------------------------------------

# Part B -- Task 2: WebSocket Server on Raspberry Pi and Client on ESP32

## 12. Objective

Connect an ESP32 to a WebSocket server running on a Raspberry Pi. The
ESP32 sends messages to the Raspberry Pi, and the Raspberry Pi can send
responses back.

## 13. Step 1 -- Prepare the Raspberry Pi

Use the WebSocket server created in Task 1.

Find the Raspberry Pi IP address:

``` bash
hostname -I
```

Start the server:

``` bash
python3 websocket_server.py
```

Keep the server running.

## 14. Step 2 -- Prepare Arduino IDE

1.  Open Arduino IDE.
2.  Make sure ESP32 board support is installed.
3.  Open **Sketch → Include Library → Manage Libraries**.
4.  Search for and install:
    -   `WebSockets` (the library providing `WebSocketsClient`)
    -   `DHT sensor library` by Adafruit
    -   `Adafruit Unified Sensor`, if requested by the DHT library

## 15. Step 3 -- Configure ESP32 Wi-Fi and WebSocket

Create a new Arduino sketch.

Use the following code:

``` cpp
#include <WiFi.h>
#include <WebSocketsClient.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

const char* websocket_server = "RASPBERRY_PI_IP";
const int websocket_port = 8765;

WebSocketsClient webSocket;

void webSocketEvent(
    WStype_t type,
    uint8_t * payload,
    size_t length
) {
    switch (type) {
        case WStype_CONNECTED:
            Serial.println("Connected to WebSocket server");
            webSocket.sendTXT("Hello from ESP32!");
            break;

        case WStype_DISCONNECTED:
            Serial.println("Disconnected from WebSocket server");
            break;

        case WStype_TEXT:
            Serial.printf(
                "Received from server: %s\n",
                (char*)payload
            );
            break;

        case WStype_ERROR:
            Serial.println("WebSocket connection error");
            break;

        default:
            break;
    }
}

void setup() {
    Serial.begin(115200);

    WiFi.begin(ssid, password);
    Serial.println("Connecting to Wi-Fi...");

    while (WiFi.status() != WL_CONNECTED) {
        delay(1000);
    }

    Serial.println("Connected to Wi-Fi");
    Serial.println(WiFi.localIP());

    webSocket.begin(
        websocket_server,
        websocket_port,
        "/"
    );

    webSocket.onEvent(webSocketEvent);
}

void loop() {
    webSocket.loop();

    static unsigned long lastTime = 0;
    unsigned long now = millis();

    if (now - lastTime > 5000) {
        lastTime = now;
        webSocket.sendTXT("Ping from ESP32");
    }
}
```

Update these values before uploading:

-   `YOUR_WIFI_SSID`: your Wi-Fi name.
-   `YOUR_WIFI_PASSWORD`: your Wi-Fi password.
-   `RASPBERRY_PI_IP`: the IP address of the Raspberry Pi.

## 16. Step 4 -- Upload and Test

1.  Connect ESP32 to your computer using USB.
2.  Select the correct ESP32 board and port in Arduino IDE.
3.  Upload the sketch.
4.  Open Serial Monitor.
5.  Set the baud rate to `115200`.
6.  Check that ESP32 connects to Wi-Fi and the WebSocket server.
7.  Check the Raspberry Pi terminal for received messages.

Expected ESP32 output:

``` text
Connecting to Wi-Fi...
Connected to Wi-Fi
Connected to WebSocket server
Received from server: Server received: Hello from ESP32!
```

Expected Raspberry Pi output:

``` text
Client connected
Received from client: Hello from ESP32!
Received from client: Ping from ESP32
```

------------------------------------------------------------------------

# Part C -- Appendix A.1: Test a JSON PUT Request Using Flask

## 17. Objective

Create a Flask endpoint that receives JSON data through an HTTP PUT
request.

## 18. Step 1 -- Install Flask and Requests

``` bash
pip install flask requests
```

## 19. Step 2 -- Create the Flask Server

Create:

``` text
flask_server.py
```

Add:

``` python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/control', methods=['PUT'])
def update_light():
    if request.is_json:
        data = request.get_json()

        print(data)

        return jsonify({
            "message": "Data received",
            "data": data
        }), 200

    return jsonify({
        "error": "Invalid JSON data"
    }), 400


if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Run:

``` bash
python flask_server.py
```

## 20. Step 3 -- Send a PUT Request

Create:

``` text
test_client.py
```

Add:

``` python
import requests

url = "http://127.0.0.1:5000/control"

data = {
    "light_level": 100,
    "status": "on"
}

response = requests.put(url, json=data)

print(response.status_code)
print(response.json())
```

Run:

``` bash
python test_client.py
```

Expected response:

``` text
200
{
    "message": "Data received",
    "data": {
        "light_level": 100,
        "status": "on"
    }
}
```

For a remote client, replace `127.0.0.1` with the Flask server's IP
address. The Flask server must listen on `0.0.0.0`.

------------------------------------------------------------------------

# Part D -- Appendix A.2: Run Flask and WebSocket Servers on Raspberry Pi

## 21. Objective

Run a Flask HTTP server and a WebSocket server on the same Raspberry Pi.

## 22. Step 1 -- Install Dependencies

``` bash
pip install flask websockets
```

## 23. Step 2 -- Create the Combined Server

Create:

``` text
app.py
```

Use the combined Flask and WebSocket server example from Appendix A.2 of
the lab sheet. It should:

-   Start Flask on port `5000`.
-   Start WebSocket on port `8765`.
-   Track connected WebSocket clients.
-   Receive messages from connected clients.
-   Provide HTTP routes such as `/` and `/status`.

Run:

``` bash
python app.py
```

Test the Flask service:

``` text
http://RASPBERRY_PI_IP:5000/
http://RASPBERRY_PI_IP:5000/status
```

Test the WebSocket service by connecting an ESP32 or WebSocket client
to:

``` text
ws://RASPBERRY_PI_IP:8765
```

------------------------------------------------------------------------

# Part E -- Appendix A.3: Django REST API and HTML Dashboard

## 24. Objective

Create a Django cloud application that stores temperature and humidity
readings and provides a dashboard for controlling the system.

## 25. Step 1 -- Create a Django Project

Create and activate a virtual environment:

``` bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

``` bash
pip install django djangorestframework
```

Create the project and app:

``` bash
django-admin startproject cloudserver
cd cloudserver
python manage.py startapp control
```

## 26. Step 2 -- Configure settings.py

Open:

``` text
cloudserver/settings.py
```

Add the app names to `INSTALLED_APPS`:

``` python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'rest_framework',
    'control',
]
```

For local lab testing, configure `ALLOWED_HOSTS` with the IP address or
hostnames used to access Django. Avoid using `'*'` outside a controlled
lab environment.

## 27. Step 3 -- Create the Temperature Model

Open:

``` text
control/models.py
```

Add:

``` python
from django.db import models

class temperatureData(models.Model):
    NodeID = models.TextField()
    Humidity = models.FloatField()
    c_temperatur = models.FloatField()
    f_temperatur = models.FloatField()
    timestamp = models.DateTimeField(auto_now_add=True)
```

## 28. Step 4 -- Run Database Migrations

``` bash
python manage.py makemigrations
python manage.py migrate
```

## 29. Step 5 -- Create the REST API View

Open:

``` text
control/views.py
```

Add:

``` python
from rest_framework.views import APIView
from rest_framework.response import Response
from .models import temperatureData

class temperaturDataView(APIView):

    def post(self, request):
        NodeID = request.data.get('NodeId')
        humidity = request.data.get('h_level')
        c_temperature = request.data.get('c_level')
        f_temperature = request.data.get('f_level')

        temperatureData.objects.create(
            NodeID=NodeID,
            Humidity=humidity,
            c_temperatur=c_temperature,
            f_temperatur=f_temperature
        )

        return Response({"Status": "success"})
```

## 30. Step 6 -- Configure Django URLs

Open:

``` text
cloudserver/urls.py
```

Add:

``` python
from django.contrib import admin
from django.urls import path
from control import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path(
        'api/fan',
        views.temperaturDataView.as_view(),
        name='temperaturDataView'
    ),
]
```

## 31. Step 7 -- Start the Django Server

``` bash
python manage.py runserver 0.0.0.0:8000
```

The API endpoint is:

``` text
http://DJANGO_SERVER_IP:8000/api/fan
```

The Raspberry Pi will send sensor data to this endpoint using HTTP POST.

## 32. Step 8 -- Create the Dashboard

Create an HTML template with buttons for:

-   Turn ON
-   Turn OFF
-   Auto Mode

The dashboard sends HTTP PUT requests to the Flask server's `/control`
endpoint.

Example JavaScript function:

``` javascript
async function sendCommand(command) {
    const response = await fetch(
        'http://RASPBERRY_PI_IP:5000/control',
        {
            method: 'PUT',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                command: command
            })
        }
    );

    if (response.ok) {
        alert('Command sent successfully');
    } else {
        alert('Error sending command');
    }
}
```

Example dashboard buttons:

``` html
<button onclick="sendCommand('ON')">Turn On</button>
<button onclick="sendCommand('OFF')">Turn Off</button>
<button onclick="sendCommand('Auto')">Auto Mode</button>
```

The dashboard should be served through Django or another suitable
frontend server. If it is hosted on a different origin, configure CORS
on Flask.

------------------------------------------------------------------------

# Part F -- Appendix A.4: Raspberry Pi WebSocket and Flask Integration

## 33. Objective

Implement the Fog layer. The Raspberry Pi receives sensor readings from
ESP32, forwards changed readings to Django, and sends control commands
back to ESP32.

## 34. Step 1 -- Install Required Libraries

``` bash
pip install flask flask-cors websockets requests
```

## 35. Step 2 -- Create WF_app.py

Create:

``` text
WF_app.py
```

The file should contain the following main parts.

### A. Flask and WebSocket setup

-   Create a Flask application.
-   Enable CORS if the dashboard is served from another origin.
-   Maintain a set of connected WebSocket clients.
-   Store the latest temperature.
-   Store the current mode, initially Manual.
-   Define the temperature threshold.

Example configuration:

``` python
latest_Temperature_level = None
Setmode = "Manual"
threshold = 40
clients = set()
```

### B. Forward sensor readings to Django

Create a function that sends the sensor values to the Django API:

``` python
import requests

def send_to_server(NodeId, h_level, c_level, f_level):
    data = {
        "NodeId": NodeId,
        "h_level": h_level,
        "c_level": c_level,
        "f_level": f_level
    }

    response = requests.post(
        "http://DJANGO_SERVER_IP:8000/api/fan",
        json=data
    )

    print(
        "Response from Django:",
        response.status_code,
        response.reason
    )
```

Replace `DJANGO_SERVER_IP` with the actual Django server address.

### C. Handle incoming ESP32 messages

The WebSocket handler should:

1.  Receive the message from ESP32.
2.  Split the message into Node ID, humidity, Celsius and Fahrenheit
    values.
3.  Convert the temperature values to numbers.
4.  Compare the new temperature with the previously received
    temperature.
5.  Forward the readings to Django when the Celsius temperature changes.
6.  Check whether the system is in Manual or Auto mode.
7.  In Auto mode, compare the temperature with the threshold and send an
    LED command.

The ESP32 message format should be:

``` text
HT001, 65.0, 30.0, 86.0
```

**Important:** Ensure both sides use the same comma-separated message
format. Trim whitespace from each value before converting it.

### D. Handle dashboard commands

Create a Flask route:

``` text
/control
```

It should accept HTTP PUT requests containing JSON, for example:

``` json
{
    "command": "ON"
}
```

The route should pass the command to the WebSocket clients.

### E. Implement Manual and Auto modes

The expected behaviour is:

  Mode     Command or condition                Expected LED behaviour
  -------- ----------------------------------- ------------------------
  Manual   ON                                  LED ON
  Manual   OFF                                 LED OFF
  Auto     Temperature below threshold         LED OFF
  Auto     Temperature at or above threshold   LED ON

The lab appendix provides the starting structure and comments for
completing these sections.

### F. Start both servers

Run Flask in a separate thread and WebSocket in the main asyncio event
loop, following Appendix A.4.

The services should use:

  Service       Port
  ----------- ------
  Flask         5000
  WebSocket     8765

------------------------------------------------------------------------

# Part G -- Appendix A.5: ESP32 Edge Device with DHT11 and LED

## 36. Objective

Configure the ESP32 to read temperature and humidity from DHT11, send
readings to Raspberry Pi, and receive commands to control an LED.

## 37. Step 1 -- Connect Hardware

  Component      ESP32 connection
  -------------- ------------------------------------
  DHT11 VCC      3.3V
  DHT11 GND      GND
  DHT11 DATA     GPIO 14
  LED positive   GPIO 4 through a suitable resistor
  LED negative   GND

Check the pin labels on your DHT11 module before connecting it.

## 38. Step 2 -- Configure Arduino Libraries

Install:

-   DHT sensor library by Adafruit
-   Adafruit Unified Sensor
-   WebSockets library

## 39. Step 3 -- Configure the ESP32 Code

Create:

``` text
DHT_ESP32.ino
```

Use the ESP32 code structure from Appendix A.5 of the lab sheet.

Configure these values:

``` cpp
#define DHTPIN 14
#define ledPin 4
#define DHTTYPE DHT11

const char *NodeID = "HT001";

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

const char* websocket_server = "RASPBERRY_PI_IP";
const int websocket_port = 8765;
```

## 40. Step 4 -- Read Sensor Values

The ESP32 should read:

``` cpp
float h = dht.readHumidity();
float t = dht.readTemperature();
float f = dht.readTemperature(true);
```

Check for invalid readings:

``` cpp
if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println("Failed reception");
    return;
}
```

## 41. Step 5 -- Send Sensor Data

Construct the message using the agreed format:

``` cpp
String data =
    String(NodeID) + "," +
    String(h) + "," +
    String(t) + "," +
    String(f);

webSocket.sendTXT(data);
```

Send readings periodically, for example every five seconds.

## 42. Step 6 -- Receive LED Commands

Inside the WebSocket text event, implement the LED control logic:

``` cpp
if (command == "ON") {
    digitalWrite(ledPin, HIGH);
}
else if (command == "OFF") {
    digitalWrite(ledPin, LOW);
}
```

Also handle Manual and Auto mode commands consistently with the
Raspberry Pi control logic.

## 43. Step 7 -- Upload and Test

1.  Connect ESP32 to the computer.
2.  Select the ESP32 board and port.
3.  Upload the sketch.
4.  Open Serial Monitor at `115200`.
5.  Confirm Wi-Fi connection.
6.  Confirm WebSocket connection.
7.  Check sensor readings.
8.  Test LED commands from the dashboard.

------------------------------------------------------------------------

# Part H -- Final System Testing

## 44. Functional Test Checklist

  ------------------------------------------------------------------------
                           No. Test case             Expected result
  ---------------------------- --------------------- ---------------------
                             1 Raspberry Pi client   Connection
                               connects to server    established

                             2 Client sends a        Server receives
                               message               message

                             3 Server sends a        Client receives
                               response              response

                             4 ESP32 connects to     WebSocket connection
                               Raspberry Pi          established

                             5 ESP32 reads DHT11     Temperature and
                                                     humidity displayed

                             6 ESP32 sends sensor    Raspberry Pi receives
                               data                  readings

                             7 Temperature changes   Raspberry Pi forwards
                                                     changed reading to
                                                     Django

                             8 Django receives       Data saved in
                               sensor data           database

                             9 Dashboard sends       ESP32 switches LED ON
                               Manual ON             

                            10 Dashboard sends       ESP32 switches LED
                               Manual OFF            OFF

                            11 Dashboard selects     Raspberry Pi applies
                               Auto                  threshold logic

                            12 Auto temperature is   LED switches OFF
                               below threshold       

                            13 Auto temperature      LED switches ON
                               reaches/exceeds       
                               threshold             
  ------------------------------------------------------------------------

## 45. Final Verification

Verify each layer separately:

### Edge layer

-   ESP32 connects to Wi-Fi.
-   DHT11 provides valid readings.
-   ESP32 sends sensor readings.
-   LED responds to commands.

### Fog layer

-   Raspberry Pi WebSocket server is running.
-   Raspberry Pi receives ESP32 messages.
-   Flask server is accessible.
-   Raspberry Pi forwards changed readings to Django.
-   Raspberry Pi sends control commands to ESP32.

### Cloud layer

-   Django server is running.
-   REST API receives sensor readings.
-   Database stores readings.
-   Dashboard sends control commands to Flask.

------------------------------------------------------------------------

## 46. Important Configuration Values

Replace all example values with your actual network and device
configuration.

  Configuration            Example
  ------------------------ -------------------------
  WebSocket server IP      Raspberry Pi IP address
  WebSocket port           `8765`
  Flask server port        `5000`
  Django server port       `8000`
  ESP32 DHT11 pin          `GPIO 14`
  ESP32 LED pin            `GPIO 4`
  Sensor node ID           `HT001`
  Auto mode threshold      `40°C`
  Sensor update interval   `5 seconds`

## 47. Troubleshooting

  -----------------------------------------------------------------------
  Problem                             What to check
  ----------------------------------- -----------------------------------
  ESP32 cannot connect to Wi-Fi       SSID, password and Wi-Fi
                                      availability

  WebSocket connection fails          Raspberry Pi IP, port `8765`,
                                      server status and firewall

  Flask endpoint is inaccessible      Flask host should be `0.0.0.0`,
                                      port and network

  Django API request fails            Django IP, port `8000`, endpoint
                                      and server status

  DHT11 returns invalid readings      Wiring, power, data pin and sensor
                                      type

  LED does not switch                 GPIO pin, LED polarity, resistor
                                      and command text

  Django does not save data           JSON field names, model and
                                      migrations
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 48. Implementation Order

Complete the lab in this order:

1.  [ ] Task 1 -- Raspberry Pi WebSocket server and client.
2.  [ ] Challenge 01 -- Custom WebSocket responses.
3.  [ ] Task 2 -- Raspberry Pi WebSocket server and ESP32 client.
4.  [ ] Appendix A.1 -- Flask JSON PUT request.
5.  [ ] Appendix A.2 -- Run Flask and WebSocket together.
6.  [ ] Appendix A.3 -- Django REST API and dashboard.
7.  [ ] Appendix A.4 -- Raspberry Pi Fog layer integration.
8.  [ ] Appendix A.5 -- ESP32 DHT11 and LED integration.
9.  [ ] Final testing -- Verify the complete Edge--Fog--Cloud system.

------------------------------------------------------------------------

## 49. Notes

-   Use the same Wi-Fi network for devices communicating over the local
    network.
-   Replace all placeholder IP addresses and credentials before running
    the code.
-   Keep the WebSocket and Flask services running while testing the
    ESP32.
-   The Raspberry Pi is the Fog layer; the ESP32 is the Edge layer;
    Django is the Cloud layer.
-   The lab sheet provides example code and incomplete sections.
    Complete the marked control logic and test the integration.
-   The threshold of `40°C` is the example value in the lab sheet. It
    can be changed if your lab instructions or demonstrator require a
    different value.
-   Do not expose development servers or unauthenticated control
    endpoints directly to the public internet.
