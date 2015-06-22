# overview

The feeds website can be set up to display various live data in the browser. See also [live camera data](https://github.com/acfr/snark/wiki/get-started-with-image-data#wiki-live_camera_data).

## backend

`snark-webframes` is a http server which can connect to various data streams and return a snapshot of data in different formats such as: text/plain and image/jpg.

It takes 3 json configuration files:
* robot config: defines feeds - host, port, data size (bytes) and binary format
* publish config: defines how to consume feed data
* web backend config: defines how to output a feed "frame" in some format and what the content type is

See the [example setup - backend](#backend-1) section for configuration file syntax.

### streaming

Streaming images is supported through the use of websockets. This project uses [websocketd](http://websocketd.com).

The `snark-frames` websocketd endpoint uses the same 3 configuration files above to connect and stream live data.

## frontend

The frontend config specifies which feeds to display and how to connect to them. Different backends can be specified to retrieve feed frames.

The frontend requires a simple http file server to be installed. It is installed to `<web_root>/feeds` (this path can be configured through the cmake setting `snark_web_frontend_dir` default: `/var/www/html/feeds`). The frontend configuration files should be placed in the directory: `<web_root>/feeds/config`.

# build instructions

    src_dir=~/src/snark
    build_dir=~/build/snark
    mkdir -p $build_dir
    cd $build_dir
    cmake $src_dir
    
    # enable the cmake option snark_build_web
    # enable the cmake option snark_build_web_frontend
    # enable the cmake option snark_build_web_websocket
    # configure the cmake option snark_web_frontend_dir

    make
    sudo make install

# example setup

## backend

/usr/local/etc/example/robot.json

    {
        "ir":
        {
            "address": "localhost",
            "port": 10000,
            "binary": "t,3ui,304128ub",
            "size": 304148
        }
    }

/usr/local/etc/example/publish.json

    {
        "ir":
        {
            "command": "cv-cat --id=3"
        }
    }

/usr/local/etc/example/web.backend.json

    {
        "ir":
        {
            "content-type": "image/jpg",
            "command": "cv-cat 'timestamp;encode=jpg;head=1' --output=no-header"
        }
    }

* ir - name of the feed
* content-type - the content-type of the command output
* command - command to be run to output a frame

The name will be used to look up the feed source address, port and packet size in the publish and robot config (in that order).
If the feed source address, port and size are found, a connection will first be made and 1 frame will be piped to the command. If not found, the command is simply run.

There is an optional `xpath` entry which can be used to look up the feed information in the publish and robot config.

    {
        "ir":
        {
            "xpath": "ir/publisher/data",
            "content-type": "image/jpg",
            "command": "cv-cat 'timestamp;encode=jpg;head=1' --output=no-header"
        }
    }

The feed source address, port and packet size will be looked up following the xpath "ir/publisher/data" in the publish and robot config.

Start snark-webframes:

    snark-webframes --config=/usr/local/etc/example/web.backend.json --publish-config=/usr/local/etc/example/publish.json --robot-config=/usr/local/etc/example/robot.json --port=7000

### streaming through websocketd

/usr/local/etc/websocketd/snark-frames.json

    {
        "config":
        {
            "backend": "/usr/local/etc/example/web.backend.json",
            "robot": "/usr/local/etc/example/robot.json",
            "publish": "/usr/local/etc/example/publish.json"
        }
    }

Start websocketd:

    sudo service websocketd start

### data stream

Simulate IR feed if required:

    ir_format=$( name-value-get ir/binary < /usr/local/etc/example/robot.json )
    ir_size=$( name-value-get ir/size < /usr/local/etc/example/robot.json )
    ir_port=$( name-value-get ir/port < /usr/local/etc/example/robot.json )
    cat ir.bin | csv-play --binary $ir_format | io-publish --size $ir_size tcp:$ir_port

## frontend

\<web_root>/feeds/config/web.frontend.json

    {
        "host": "http://localhost:7000",
        "ir":
        {
            "type": "image"
        }
    }

* host - URL to feed source, in this setup it is the URL to `snark-webframes` on the backend
* ir - name of the feed
* type - type of data to be displayed (options: image, text, graph)
    * image: any browser-supported image format
    * text: plain text
    * graph: the data received is expected to be a single numerical value which will be graphed

optional:
* url - specifies the full URL to retrieve a frame to display, the default url is formed by `<host>/<feed name>` e.g. http://localhost:7000/ir

each feed block may contain refresh options:

    "refresh":
    {
        "interval": <number>,
        "auto": true
    }

* auto: true or false, specifies if auto refresh is enabled or disabled respectively; if an interval is specified auto defaults to true
* interval: the auto refresh interval in seconds

`"type": "text"` options:

    "text":
    {
        "show_items": <number>
    }

* show_items: number of text "frames" to show

`"type": "csv"` options:

    "csv":
    {
        "min": "csv min values",
        "min_color": "css-color",
        "max": "csv max values",
        "max_color": "css-color",
        "alert": true
    }

* min: csv min values e.g. set min value of 3rd field: ,,40
* min_color: css color, values below its specified min (if any) will be colored, default: orange
* max: csv max values e.g. set max values of 5th and 7th fields: ,,,,100,,10
* max_color: css color, values above its specified max (if any) will be colored, default: red
* alert: values which are out of range will trigger a panel alert

`"type": "graph"` options:

    "graph":
    {
        "min": <number>,
        "max": <number>,
        "units": "<unit>",
        "thresholds": [
            {
                "value": <number>,
                "color": "<css-color>",
                "alert": true
            }
        ]
    }

* min: graph min value
* max: graph max value
* units: units to display on graph
* thresholds: array of thresholds
    * value: received values less than or equal to this value will colored by the corresponding color
    * color: any css recognized color string
    * alert: true or false, enables alert if a received value falls within this threshold

### streaming example

\<web_root>/feeds/config/stream.web.frontend.json

    {
        "websocket": "ws://localhost:8888/snark-frames",
        "ir":
        {
            "type": "stream"
        }
    }

* websocket - URL to websocket server, in this setup it is the URL to websocketd on the backend using the snark-frames endpoint

`"type": "stream"` options:

    "stream":
    {
        "autoplay": false
    }

* autoplay: true or false, autoplay stream on load

## view

Start a simple http server if none is installed:

    cd <web_root>
    sudo python -m SimpleHTTPServer 80

Go to <http://localhost/feeds>.

See also:

* frontend config description: `<source>/web/frontend/readme.txt`
* frontend config example: `<source>/web/frontend/examples/web.frontend.json`

# point clouds

The feeds website also has a page to view point clouds: <http://localhost/feeds/point-cloud.html>.

This page requires `tcp-ws-server` (streams tcp data over websockets) to be running. An init script is provided for this service (`/etc/init.d/tcp-ws-server`).

It has a dependency on [Autobahn|Python](http://autobahn.ws/python/) which can be installed by:

    sudo pip install autobahn[twisted]

The page can be configured to connect to any tcp data stream of points where each point consists of 3 32-bit floats: x,y,z.