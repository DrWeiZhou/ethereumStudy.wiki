参照[https://github.com/wanzhiguo/ethstudy/wiki](https://github.com/wanzhiguo/ethstudy/wiki)
# 安装go-ethereum，solc 
* 编译go-ethereum时使用`make all`，除`geth`外的其他命令如`bootnode`在`/go-ethereum/build/bin`下
#  建立两个节点的私有链
* > geth --datadir ./ init genesis.json
* 创世文件'genesis.json'参照[https://github.com/ethereum/go-ethereum](https://github.com/ethereum/go-ethereum)下Operating a private network
* docker容器保存成weizhou/ethereum:p2p
# 创建docker网络
* 参照[Docker容器互联方法--篇二](http://dockone.io/article/1156)
```
docker network create ethereum
docker run -it --net=ethereum --name node1 -p 30303:30303 weizhou/ethereum:p2p
docker run -it --net=ethereum --name node2 -p 30304:30304 weizhou/ethereum:p2p
```
* node1中创建网络，node2中新建目录后，在目录中建立创世块，创建同id网络
> geth --datadir ./ --networkid 4321 console
* node2中安装ping
> ping node1 ##获得ip
> admin.addPeer("enode://9faf2971196910d5db61de889568e2249a39c49025d851c33fe9138ddf9863035aab88e25d60d477207c9bd6e964f73c7dea588e4a03cb514096fb63739e100d@172.18.0.2:30303") ##node1的enode@node1的ip地址
* 使用`admin.peers`可以查看到连接好的网络

# 参考：
* https://omarmetwally.blog/2017/07/25/how-to-create-a-private-ethereum-network/
* https://github.com/wanzhiguo/ethstudy/wiki