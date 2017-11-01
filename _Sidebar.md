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
    * [.getSimpleDesc()](Home#API_getSimpleDesc)
    * [.getIeeeAddr()](Home#API_getIeeeAddr)
    * [.getNwkAddr()](Home#API_getNwkAddr)
    * [.foundation()](Home#API_foundation)
    * [.functional()](Home#API_functional)
    * [.read()](Home#API_read)
    * [.write()](Home#API_write)
    * [.bind()](Home#API_bind)
    * [.unbind()](Home#API_unbind)
    * [.report()](Home#API_report)
    * [.dump()](Home#API_dump)

**Appendix**  
* [Debug Messages](Home#Debug)

**[[Tutorial | Tutorial]]**  
* [[Hardware| Tutorial#Hardware]]
* [[How to use zigbee-shepherd?| Tutorial#Usage]]
* [[A simple application| Tutorial#SimpleApp]]
* [[Installing Node.js on a Raspberry Pi 3| Tutorial#Rasp3]]