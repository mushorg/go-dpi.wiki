go-dpi comes with an example application in order to demonstrate some of its capabilities. You may install the example application to the GOBIN directory by running the following command inside the go-dpi base directory.

```shell
go install ./godpi_example
```
 
Afterwards, the example application will be available at `$GOBIN/godpi_example`.
 
The example app can read the packets either from a dump file, or from a given device. Please note that reading from a device may need superuser capabilities. Therefore, the example app can be run in the following two ways:
 
By providing a dump file:

```shell 
$GOBIN/godpi_example -filename godpi_example/dumps/http.cap
```
 
or by providing a device:

 ```shell
sudo $GOBIN/godpi_example -device wlan0
```

If neither a filename nor a device is given, the app will try to read from the default path “godpi_example/dumps/http.cap”, which is contained in go-dpi.
 
Either way, the app will print, for each packet, the protocol detected by the library and the wrappers. When the app is interrupted by pressing `Ctrl+C` in the console (or when the entire dump file has been read), some statistics will be shown about the detected protocols.
 
The execution of the app without any input should yield the following result by reading the default dump file:

```
Packet 1: Identified as HTTP
Wrappers could not identify
Packet 2: Identified as HTTP
Wrappers could not identify
<-- snip -->
Packet 13: Identified as DNS
libprotoident says DNS
Packet 14: Identified as HTTP
Wrappers could not identify
Packet 15: Identified as HTTP
Wrappers could not identify
Packet 16: Identified as HTTP
Wrappers could not identify
Packet 17: Identified as DNS
nDPI says DNS
Packet 18: Identified as HTTP
libprotoident says HTTP
<-- snip -->
Packet 43: Identified as HTTP
Wrappers could not identify
 
Number of packets: 43
Number of packets identified: 43
Protocols identified:
 map[HTTP:41 DNS:2]
```

Running the example app is also possible by using the [[Docker image]].