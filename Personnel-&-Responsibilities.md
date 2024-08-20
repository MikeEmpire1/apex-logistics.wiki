#### <u>Store Manager</u>:
-> Interfaces with **vendors** and receives csv file of _new **inventory**_. <br/>
-> Enters newly received inventory data into _Inventory Database_. <br/>
-> Creates and issues _**storage order**_ to **Store Marshalls** <br/>
-> Interfaces with vendors and receives csv file of _delivery request_. <br/>
-> Interfaces with vendors and raises an objection if _delivery request_ item(s) are not in inventory. <br/>
-> Creates and issues _**retrieval order**_ to **Store Marshalls** <br/>
-> Converts completed _**retrieval orders**_ to _**delivery orders**_ <br/>
-> Alerts Transport Manager of _**delivery order**_. <br/>

#### <u>Store Marshalls</u>:
-> Receives _**storage order**_ from Store manager for newly arrived inventory for storage. <br/>
-> Stores newly received inventory on warehouse shelves; specifies shelf ID. <br/>
-> Receives _**retrieval order**_ from Store manager for inventory items needed to fulfil customer purchases. <br/>
-> Retrieves inventory from warehouse shelves; specifies items removed from warehouse storage. <br/>

#### <u>Transport Manager</u>:
-> Receives _**delivery order**_ from Store Manager. <br/>
-> Assigns _**delivery orders**_ to **Delivery Officers**. <br/>
-> Adds or removes (modifies) **vehicles** in the transport fleet. <br/>
-> Creates rutine maintenance schedules for **vehicles** in company fleet. <br/>
-> Receives **maintenance requests** from Delivery officers. <br/>
-> Approve and converts **maintenance requests** to **maintenance orders** on **vehicles** before Maintenance Officer can proceed. <br/>

#### <u>Delivery Officer</u>:
-> Receives _**delivery order**_ from Transport Manager. <br/>
-> Delivers items on _**delivery order**_ to end customers. <br/>
-> (Issues **maintenance requests**) Reports vehicle issues (low fuel | weak/blown tire | cracked screen | etc) for maintenance to Transport manager. <br/>

#### <u>Maintenance Officer</u>:
-> Parks vehicles in garage after delivery day (collects key from Delivery Officer). <br/>
-> Issues vehicles (keys) from garage to Delivery officers. <br/> 
-> Performs scheduled rutine maintenance check on vehicles. <br/>
-> Receives **maintenance orders** from Transport Manager. <br/>
-> Completes **maintenance orders**. <br/>