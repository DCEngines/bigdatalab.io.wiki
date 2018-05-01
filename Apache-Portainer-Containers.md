# Apache Portainer Containers

This section provides the list of containers in tabular form showing container’s information such as:
* Name,
* State, which can use for filtering,
* Quick actions for checking container’s log, inspect container, console access of container, and resource usage statistics about the container.
* Image name,
* Container’s IP Address,
* Published Ports.

==== Image Here ====

Apart from above description, it also provides some action buttons:

* **Start:** Start one or more stopped containers.
* **Stop:** Stop one or more running containers.
* **Kill:** Kill one or more running containers.
* **Restart:** Restart one or more containers.
* **Pause:** Pause all processes within one or more containers.
* **Resume:** Resume all processes within one or more containers.
* **Remove:** Remove one or more containers.
* **Add container:** Create a new container. 

  ==== Image Here ====

  Following are the configuration options on Add Container page:
  * **Name:** Name of the container.
  * **Image configuration:**
    * **Name:** Name of the image which container is to be created.
    * **Registry:** Registry from where the image will pulled if not present on active EndPoint.  
    * **Always pull the image:** When enabled, It will automatically try to pull the specified image before creating the container.
  * **Ports configuration:** 
    * **Publish all exposed ports:** When enabled, it will let Docker automatically map a random port on the host to each one defined in the image Dockerfile.
    * **Port mapping:** map host port to container port.
  * **Advanced container settings:**
    * **Command:**
      * **Command:** Sets the command to be executed when running the image.
      * **Entry Point:** To configure a container that will run as an executable.
      * **Working Dir:** Sets the working directory for any command(Command or Entry Point).
      * **Console:** Only one of the below is allowed to be enabled.
      * **Interactive & TTY (-i -t):** Keep STDIN open even if not attached and Allocate a pseudo-tty.
      * **Interactive (-i):** Keep STDIN open even if not attached only.
      * **TTY (-t):** Allocate a pseudo-tty only.
      * **None:** Both are disabled.
    * **Network:**
      * **Network:** Connect a container to a network.
      * **Overlay Network Name:** Connect a container to an attachable overlay network. Above drop down option does list down the attachable overlay network. 
      * **Hostname:** Container host name.
      * **Domain Name:** Set custom DNS search domain.
      * **Mac Address:** Container MAC address.
      * **IPv4 Address:** IPv4 address.
      * **IPv6 Address:** IPv6 address.
      * **Host file entries:** add host:ip in container /etc/hosts file.
    * **ENV:** Set environment variables of container.
    * **Labels:** key-value pair to apply metadata to Docker objects.
    * **Restart Policy:** Only one of the below is allowed to be enabled.
      * **Never:** Do not automatically restart the container when it exit. This is the default.
      * **Always:** Always restart the container regardless of the exit status. When you specify always, the Docker daemon will try to restart the container indefinitely.
      * **On failure:** Restart only if the container exits with a non-zero exit status.
Unless stopped: Always restart the container regardless of the exit status, but do not start it on daemon startup if the container has been put to a stopped state before.
    * **Runtime & Resources:**
      * **Runtime:**
         * **Privileged mode:** It will enable access to all devices on the host as well as allowing the container nearly all the same access to the host as processes running outside containers on the host. This is disabled by default.
         * **Devices:** It allows to specify one or more devices that will be accessible within the container.
      * **Resources:** 
        * **Memory reservation:** Memory soft limit (format: <number>[<unit>]). The number is a positive integer. The unit can be one of b, k, m, or g.
        * **Memory limit:** Memory limit (format: <number>[<unit>]). The number is a positive integer. The unit can be one of b, k, m, or g. Minimum is 4M.
        * **CPU limit:** Number of CPUs. THe number is a fractional number. 0.000 means no limit.