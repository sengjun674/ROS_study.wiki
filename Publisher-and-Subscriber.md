# What is Publisher and Subscriber?

Publisher and Subscriber are classes of ROS(Robot Operating System) for sending and receiving message, especially topic.

By using both classes, you can make files to communicate with topic.

(Actually, I don't know other ways like Service and Action, so maybe other ways also use the same classes... Anyway, in this page I deal only topic.)

# How to use them?

To the best of my knowledge, It is simple. You just need to use two line of code for sending and receiving message.

You can know how to use is by some examples.

- example (https://velog.io/@7cmdehdrb/PublisherAndSubscriber)

```
#!/usr/bin/python

import rospy
from random import randint
from std_msgs.msg import Int64


if __name__ == '__main__':
    rospy.init_node("publisher_test")

    publisher = rospy.Publisher(
        name="simple_pub", data_class=Int64, queue_size=1)

    r = rospy.Rate(1)
    while not rospy.is_shutdown():

        msg = Int64()
        msg.data = randint(0, 255)

        rospy.loginfo(msg)

        publisher.publish(msg)

        r.sleep()
```

- document

> `rospy.Pulisher(topic_name, msg_class, queue_size=None)`<br/>
> `rospy.Subscriber(topic_name, msg_class, callback=None, queue_size=None)`

There are other optional arguments. You can find them on documents.

> https://docs.ros.org/en/melodic/api/rospy/html/rospy.topics.Publisher-class.html<br/>
> https://docs.ros.org/en/melodic/api/rospy/html/rospy.topics.Subscriber-class.html

