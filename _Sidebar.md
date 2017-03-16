**[Overview](#Overview)**  
* [Installation](#Installation)  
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
* Events
    * ['ready'](#EVT_ready)
    * ['error'](#EVT_error)
    * ['permitJoining'](#EVT_permit)
    * ['ind'](#EVT_ind)
        - [devIncoming](https://github.com/zigbeer/zigbee-shepherd#devincoming)
        - [devLeaving](https://github.com/zigbeer/zigbee-shepherd#devleaving)
        - [devChange](https://github.com/zigbeer/zigbee-shepherd#devchange)
        - [devStatus](https://github.com/zigbeer/zigbee-shepherd#devstatus)
        - [attReport](https://github.com/zigbeer/zigbee-shepherd#attreport)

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

**[[Tutorial | Tutorial]]**  
* [Hardware](#Hardware)
* [How to use zigbee-shepherd?](#Usage)
* [A simple application](#SimpleApp)
* [Installing Node.js on a Raspberry Pi 3](#Rasp3)

**Appendix**  
* [Debug Messages](#Debug)