**Install gnmi_cli on your host VM**
1. git clone https://github.com/openconfig/gnmi.git
2. cd ~/gnmi
3. go build -o gnmi_cli ./cmd/gnmi_cli/gnmi_cli.go (You need atleast go 1.22++)
4. chmod +x gnmi_cli
5. ./gnmi_cli -h
You should now finally see:
Usage of ./gnmi_cli:
  -a string
        Address of the gNMI target (host:port)




******SAMPLE COMMAND******

**In one terminal run**

./gnmi_cli -a 127.0.0.1:8080 -insecure -t DEVICE_LOCAL \
  -qt s \
  -proto "subscribe: {
    prefix: {
      target: 'DEVICE_LOCAL'
    },
    subscription: {
      path: {
        elem: [
          { name: 'openconfig-interfaces:interfaces' },
          { name: 'interface', key: { key: 'name', value: 'Ethernet0' } },
          { name: 'state' },
          { name: 'admin-status' }
        ]
      },
      mode: ON_CHANGE
    },
    mode: STREAM,
    encoding: JSON
  }"


**In another terminal run**

sudo config interface shutdown Ethernet0

sleep 2

sudo config interface startup Ethernet0
