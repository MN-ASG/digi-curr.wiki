In order to support digital competencies and learning objectives, a platform simulation can be effective. Abstract explanations of complex system interactions (e.g. narratives accompanied by architectural diagrams) come alive when supported with direct, hands-on experience. Fortunately, modern computing hardware combined with powerful open source software opens up educational possibilities unimaginable even ten years ago. 

It is possible to create and operate complex digital pipelines entirely as virtualized infrastructure. The software required to do this is powerful, reliable, and free for academic use. While we do not endorse any particular products at this time, some faculty have found that HashiCorp Vagrant and Oracle VirtualBox are a useful combination. Once installed, launching any number of fully configured virtual machines (based on open source operating systems such as Ubuntu or CentOS) from online repositories is exceedingly simple and fast.

These machines can interoperate with each other in arbitrary topologies, exactly as a set of physical machines or blades in a rack in a data center. They can have software installed and reinstalled, and can be quickly launched and destroyed. 

There are three primary ways in which instructors can provide laboratory simulations to students:

* Simulation on student laptop
* Simulation hosted on campus compute resources
* Simulation hosted on Cloud service provider(s)

# Virtualization and Automated Software Management Lab:
We could simulate a network environment with a test/development box and production box by using Oracle Virtual Box software(free).  We could use Vagrant software (free) to install two virtual machines, one would be the development box and another one would be the production box.  We can then configure both boxes as needed with Vagrant software.  We could also create various shell scripts such as backups, updates, software installs and push them to boxes at the same time or one at a time using Vagrant to demonstrate automated software management with scripts.  Another task could be to create software code on the development box and push it to the production box.  

# Containers Lab:
We could install LXC Linux containers, each with its own operating system.  We can go over installation, configuration, management and destruction of containers.  We can also show how to manage containers from the host machine (how to look up processes running on each container, what applications are running, etc.).   Other topics can include controlling container resources, running application containers, monitoring containers and others.  