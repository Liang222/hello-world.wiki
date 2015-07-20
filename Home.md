Welcome to the hello-world wiki!

# 1. the title

# 2. the code
`myFunction` 

这是一个普通段落。

<table>
    <tr>
        <td>this is my code block</td>
    </tr>
</table>

这是另一个普通段落。
> `code`
> code
>_code_

***
横线
***

    $ this is code just use a dollar symbol

start the joint trajectory actionlib server:

    $ rosrun baxter_interface joint_trajectory_action_server.py 2>&1 &
    
To start the hand control, we just next to run the baxter_dq_control node:

    $ rosrun dq_robotics baxter_dq_control
