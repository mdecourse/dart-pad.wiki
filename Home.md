https://dart.dev/tools/webdev

pub global activate webdev

git clone https://github.com/mdecourse/dart-pad

cd dart-pad

pub get

webdev build 

cd build

use python to execute http-server_cors.py

    from http.server import HTTPServer, SimpleHTTPRequestHandler, test
    import sys

    class CORSRequestHandler (SimpleHTTPRequestHandler):
        def end_headers (self):
            self.send_header('Access-Control-Allow-Origin', '*')
            SimpleHTTPRequestHandler.end_headers(self)

    if __name__ == '__main__':
        test(CORSRequestHandler, HTTPServer, port=int(sys.argv[1]) if len(sys.argv) > 1 else 8000)

http://localhost:8000
