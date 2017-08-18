= 轻量级RPC通信框架 =
= 概述 =
= 性能 =
= 引入Jar =
= mave依赖 =
= JWS依赖 =
= 配置文件 =
= 客户端 =
= 服务端 =
= Demo =
= 服务端暴露RPC服务 =
= 服务端启动RPC端口监听 =
= 客户端使用RPC =
= 概述 =
<<BR>>
  1. FishRPC框架基于Netty4.x通信技术，结合Kryo高效java对象序列化。为java开发提供一个非常轻量RPC功能。
  1. 支持JMX查看耗时排行
  1. FishRPC理念：简单方便 & 性能高
= 性能 =
windows 8G内存  双CPU并发  1000 服务器做 加法和减法（sleep 50ms）  耗时 2s

 

= 引入Jar =
 

== mave依赖 ==
=== 客户端 ===
        <dependency>

||        	 <groupId>com.fish.rpc</groupId>||
||		    <artifactId>FishRPC-client</artifactId>||
||		    <version>1.1.1-SNAPSHOT</version>||
||    	</dependency>||
 

=== 服务端 ===
<dependency>

||        	<groupId>com.fish.rpc</groupId>||
||	    	<artifactId>FishRPC-server</artifactId>||
||	    	<version>1.1.1-SNAPSHOT</version>||
||    	</dependency>||
== JWS依赖 ==
=== 客户端 ===
    - com.fish.rpc -> FishRPC-client 1.1.1-SNAPSHOT

=== 服务端 ===
    - com.fish.rpc -> FishRPC-server 1.1.1-SNAPSHOT

= 配置文件 =
== 客户端 ==
#开启调试模式,默认false

fish.rpc.debug.mode=false

#客户端超时时间 秒

fish.rpc.client.read.timeout=10

#处理线程数 默认10

fish.rpc.system.thread.num=10

#rpc服务器

fish.rpc.server=127.0.0.1:5050

#rpc连接池设置

fish.rpc.connect.max=10

fish.rpc.connect.min=5

#获取连接对象超时时间 秒

fish.rpc.connect.timeout=3

#配置空闲连接健康检查间隔时间 秒

fish.rpc.connect.check.interval=10

 

== 服务端 ==
#开启调试模式,默认false

fish.rpc.debug.mode=false

#RPC注解扫描包

fish.rpc.scan.packages=com.fish.rpc.test.add.impl,com.fish.rpc.test.hello.impl,com.fish.rpc.test.multi.impl

#RPC服务器监听IP和端口

fish.rpc.server=127.0.0.1:5050

#服务端处理线程数 默认10

fish.rpc.server.thread.num=10

#是否开启服务器JMX,可观察当前连接数、接口耗时排名，默认为false

fish.rpc.server.jmx=true

 

= Demo =
== 服务端暴露RPC服务 ==
package com.fish.rpc.test.add.impl;

import java.util.Random;

import com.fish.rpc.RPC;

import com.fish.rpc.test.add.IAdd;

import com.fish.rpc.test.dto.Person;

@RPC//通过注解暴露服务为RPC提供服务

public class AddImpl implements IAdd{

||	@Override	||
||	public int add(int a, Person p,int b) {||
||		int sleep = new Random().nextInt(50);||
||		try {||
||			System.out.println(p);||
||			Thread.sleep(sleep);||
||		} catch (InterruptedException e) {||
||			e.printStackTrace();||
||		}||
||		return a+b;||
||	}||
||	||
||	@Override	||
||	public int add(int a,int b) {||
||		int sleep = new Random().nextInt(50);||
||		try { ||
||			Thread.sleep(sleep);||
||		} catch (InterruptedException e) {||
||			e.printStackTrace();||
||		}||
||		return a+b;||
||	}||
}

== 服务端启动RPC端口监听 ==
package com.fish.rpc.test.boot;

import com.fish.rpc.boot.FishRPC;

public class FishRPCServer {

||	public static void main(String[] args){||
||		FishRPC.start(null);//服务端监听RPC端口  参数可指定配置文件的绝对路径，如果为空，则默认读取clsspath下的fishRPC-server.properties文件||
||	}||
||	||
}

== 客户端使用RPC ==
package com.fish.rpc.test.hello;

import com.fish.rpc.core.client.FishRPCClientInit;

import com.fish.rpc.core.client.FishRPCExecutorClient;

import com.fish.rpc.test.add.IAdd;

import com.fish.rpc.test.multi.IMulti;

public class TestRPC {

||	public static void main(String[] args) {||
||		FishRPCClientInit.getInstance().init(null);//使用前在合适的初始化位置初始化客户端   参数可指定配置文件的绝对路径，如果为空，则默认读取clsspath下的fishRPC-client.properties文件||
||		try {||
||			long start = System.currentTimeMillis();||
||			IAdd add = (IAdd) FishRPCExecutorClient.getInstance().getBean(IAdd.class);||
||			int a = add.add(1, null, 1);||
||			System.out.println("IAdd.add() = " + a + ",spend:" + (System.currentTimeMillis() - start));||
||			IMulti m = (IMulti) FishRPCExecutorClient.getInstance().getBean(IMulti.class);||
||			System.out.println(m.multi(6, 5)); ||
||		} catch (Exception e) {||
||			e.printStackTrace();||
||		}||
||	}||
}




