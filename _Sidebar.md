**[Overview](Home#Overview)**  
* [Installation](#Installation)  
* [Supported Devices](#SupportedDevices)  
* [Usage](#Usage)  

**[Major Classes](#Major)**  

**[ZShepherd Class](#ZShepherdClass)**  
* APIs
    * [new ZShepherd()](#API_ZShepherd)
    * [.start()](#API_start)
    * [.stop()](#API_stop)
    * [.reset()](#API_reset)
    * [.permitJoin()](#API_permitJoin)
    * [.info()](#API_info)
    * [.mount()](#API_mount)
    * [.list()](#API_list)
    * [.find()](#API_find)
    * [.lqi()](#API_lqi)
    * [.remove()](#API_remove)
    * [.acceptDevIncoming()](#API_acceptDevIncoming)
* Events
    * ['ready'](#EVT_ready)
    * ['error'](#EVT_error)
    * ['permitJoining'](#EVT_permit)
    * ['ind'](#EVT_ind)
        - [[devIncoming | Home#devincoming]]
        - [[devLeaving | Home#devleaving]]
        - [[devChange | Home#devchange]]
        - [[devStatus | Home#devstatus]]
        - [[attReport | Home#attreport]]

**[Endpoint Class](#EndpointClass)**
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