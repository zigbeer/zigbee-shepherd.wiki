**[Overview](Home#Overview)**  
* [Installation](Home#Installation)  
* [Supported Devices](Home#SupportedDevices)  
* [Usage](Home#Usage)  

**[Major Classes](Home#Major)**  

**[ZShepherd Class](Home#ZShepherdClass)**  
* APIs
    * [new ZShepherd()](Home#API_ZShepherd)
    * [.start()](Home#API_start)
    * [.stop()](Home#API_stop)
    * [.reset()](Home#API_reset)
    * [.permitJoin()](Home#API_permitJoin)
    * [.info()](Home#API_info)
    * [.mount()](Home#API_mount)
    * [.list()](Home#API_list)
    * [.find()](Home#API_find)
    * [.lqi()](Home#API_lqi)
    * [.remove()](Home#API_remove)
    * [.acceptDevIncoming()](Home#API_acceptDevIncoming)
* Events
    * ['ready'](Home#EVT_ready)
    * ['error'](Home#EVT_error)
    * ['permitJoining'](Home#EVT_permit)
    * ['ind'](Home#EVT_ind)
        - [[devIncoming | Home#devincoming]]
        - [[devLeaving | Home#devleaving]]
        - [[devChange | Home#devchange]]
        - [[devStatus | Home#devstatus]]
        - [[attReport | Home#attreport]]

**[Endpoint Class](Home#EndpointClass)**
* APIs
    * [.getSimpleDesc()](#API_getSimpleDesc)
    * [.getIeeeAddr()](#API_getIeeeAddr)
    * [.getNwkAddr()](#API_getNwkAddr)
    * [.foundation()](#API_foundation)
    * [.functional()](#API_functional)
    * [.read()](#API_read)
    * [.bind()](#API_bind)
    * [.unbind()](#API_unbind)
    * [.report()](#API_report)
    * [.dump()](#API_dump)

**Appendix**  
* [Debug Messages](#Debug)

**[[Tutorial | Tutorial]]**  
* [[Hardware| Tutorial#Hardware]]
* [[How to use zigbee-shepherd?| Tutorial#Usage]]
* [[A simple application| Tutorial#SimpleApp]]
* [[Installing Node.js on a Raspberry Pi 3| Tutorial#Rasp3]]