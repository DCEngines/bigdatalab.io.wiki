# Apache CM-ui Networks
This section provides a list of networks in tabular form showing network’s information such as:
* Name,
* Scope,
* Driver,
* IPAM Driver,
* IPAM Subnet

![BigDataLab Apache CM-ui Networks](https://github.com/DCEngines/BigDataLab/blob/update_wiki_image/bigDataLab_wiki_resource/images/BigDataLab_Apache_Portainer_Networks.png)

Apart from above description, it also provides some action buttons:
*  **Remove:** Remove one or more networks.
* **Add network:**  Create a new network.

==== Image Here ====

  Following are the configuration options on Add network page:
  * **Name:** Name of the network.

  * **Network configuration:**
    * **subnet:** Subnet in CDIR format that represents a network segment.
    * **Gateway:** IPv4 or IPv6 Gateway for the master subnet.

  * **Driver configuration:**
    * **Driver:** Driver to manage the Network.
    * **Attachable:** Enable manual container attachment.
    * **Driver options:** Driver options are specific to the selected driver. Please refer to the selected driver documentation.

  * **Advanced configuration:**
    * **Labels:** Set metadata on a network.
    * **Restrict external access to the network:** when enabled, restrict external access of container attached to the network. By default False.
