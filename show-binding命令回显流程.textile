show binding命令回显流程：
1.编辑xml文件，生成ldp_vty_cmds.c
    设置了命令行的命令层级，回调函数，回调函数在ldp_vty_exec.c中
2.命令会执行ldp_vty_exec.c中的函数
    函数会建立起和ldp的连接，并发送一个IMSG_CTL_SHOW_LIB的消息到ldpd
    调用ldp_vty_dispatch，传入要回显的消息类型，SHOW_LIB，等ldpd给返回消息，并根据SHOW_LIB下
    指定的函数解析并显示消息
3.control.c中的消息回调收到IMSG_CTL_SHOW_LIB类型的消息，调ldpe_compose_lde，给lde发送
    IMSG_CTL_SHOW_LIB类型的消息。
4.lde收到IMSG_CTL_SHOW_LIB类型的消息，调lde_lib中的函数rt_dump，rt_dump会遍历数据结构，打包后发送给ldpe。
    rt_dump调用完后发送IMSG_CTL_END消息给ldpe，表示结束消息传输。
5.ldpe收到lde回传的IMSG_CTL_SHOW_LIB类型消息，向ldp_vty发送消息。
6.ldp_vty收到回传的消息，打印消息。
