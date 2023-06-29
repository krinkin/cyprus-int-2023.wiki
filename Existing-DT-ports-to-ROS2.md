Wikipage about DT ports to ROS2

Porting Duckietown to ROS 2 involves adapting the existing Duckietown software stack to work with ROS 2. Here are a few different approaches to port Duckietown to ROS 2:

Gradual Migration:
A step-by-step migration from ROS 1 to ROS 2 can be employed.
1. Identify a specific component or package in Duckietown that needs to be ported to ROS 2.
2. Create a ROS 2 equivalent for that component, leveraging the ROS 2 APIs and features.
3. Validate the ported component and then gradually migrate other components, one by one, until the entire Duckietown software stack is compatible with ROS 2.

Wrapper Integration:
Develop wrapper nodes or interfaces that enable communication between ROS 1 and ROS 2 nodes. This approach allows for maintaining backward compatibility with existing ROS 1 components while introducing new functionalities in ROS 2. The wrappers act as bridges, facilitating data exchange and service calls between the two middleware. With this approach, components or functionalities can be migrated to ROS 2 incrementally at a suitable pace.

Rewriting Components:
In some cases, it might be necessary to rewrite certain components or packages from scratch to fully leverage the ROS 2 framework. This approach allows for designing and developing components tailored specifically for ROS 2, incorporating the latest features and best practices. While it may be time-consuming, it provides an opportunity to optimize performance, utilize ROS 2-specific capabilities, and ensure seamless integration with the ROS 2 ecosystem.

Leveraging ROS 2 Bridges: ROS 2 provides built-in bridges that facilitate communication between ROS 1 and ROS 2 nodes. By utilizing these bridges, existing ROS 1 components in Duckietown can be connected to the ROS 2 middleware. This approach can be useful when migrating critical ROS 1 components proves challenging or requires more time. However, it is important to note that the bridges may introduce limitations and performance overhead compared to native ROS 2 integration.

https://industrial-training-master.readthedocs.io/en/melodic/_source/session7/ROS1-to-ROS2-porting.html
Link to basic ROS 1 to ROS 2 porting.

https://github.com/lgsvl/duckietown2
Sample project with DT ported to ROS2. They wrote some custom packages to make it work. 

https://industrial-training-master.readthedocs.io/en/melodic/_source/session7/ROS1-ROS2-bridge.html
This is a tutorial for using the ROS bridge, which is the same for all apps.

Overall, there aren't a lot of sample projects for DT porting to ROS2 easily available, but it is essentially the same for most apps, so we should be able to use similar techniques for our purposes.