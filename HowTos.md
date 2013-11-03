* ssh -R "0.0.0.0:7070:localhost:8000" user@example.com -i ~/.ssh/id_rsa
```javascript
(function () {
  'use strict';

  var path = require('path')
    , fs = require('fs')
    , Connection = require('ssh2')
    , net = require('net')
    , c
    , username = 'user'
    , hostname = 'example.com'
    , port = 22
    , privKey = path.join(process.env.HOME, '.ssh', 'id_rsa')
    , localAddr = 'localhost'
    , localPort = 8000
    , remotePort = 7070
    , remoteAddr = '0.0.0.0'
    ;

  c = new Connection();
  c.on('connect', function() {
    console.log('Connection :: connect');
  });
  c.on('tcp connection', function(info, accept, reject) {
    console.log('TCP :: INCOMING CONNECTION: ' + require('util').inspect(info));

    var stream = accept()
      , socket
      ;

    stream.on('data', function(data) {
      console.log('TCP :: DATA: ' + data);
    });
    stream.on('end', function() {
      console.log('TCP :: EOF');
    });
    stream.on('error', function(err) {
      console.log('TCP :: ERROR: ' + err);
    });
    stream.on('close', function(had_err) {
      console.log('TCP :: CLOSED', had_err ? 'had error' : '');
    });

    stream.pause();
    socket = net.connect(localPort, localAddr, function () {
      stream.pipe(socket);
      socket.pipe(stream);
      stream.resume();
    });
  });
  c.on('ready', function() {
    console.log('Connection :: ready');
    c.forwardIn(remoteAddr, remotePort, function(err) {
      if (err) { throw err; }
      console.log('Forwarding connections from remote server on port 7070 to node socket!');
    });
  });
  c.on('error', function(err) {
    console.log('Connection :: error :: ' + err);
  });
  c.on('end', function() {
    console.log('Connection :: end');
  });
  c.on('close', function(had_error) {
    console.log('Connection :: close', had_error ? 'had error' : '');
  });

  c.connect({
    host: hostname
  , port: port
  , username: username
  , privateKey: fs.readFileSync(privKey)
  });
}());
```