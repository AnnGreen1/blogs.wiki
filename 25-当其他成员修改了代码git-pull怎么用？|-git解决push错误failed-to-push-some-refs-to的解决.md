先不说这个问题，如果你是git小白（像我一样），理解使用都不太清楚，只会几个简单命令，这时执行一些网上搜的命令一定要慎重！慎重！！再慎重！！！就比如这个问题你就有看到了其他不一样的说法，这个时候千万又看清想好，否则真的可能“哇”的一下哭出声。。。特别是公司的代码。。      


感觉最好的办法就是建一个仓库只用来学使用git，多在自己的测试的仓库试试，不过多个账号是可能就有点麻烦了。。。。   
下面开始重点。。。。。     


--------------------------------------------------------    
git pull 命令用于从远程获取代码并合并本地的版本。    


当其他成员修改了代码（以下例子是改了同一行代码），并提交到了仓库，此时我的代码就不是最新的，如果我此时add，然后commit，然后push，就会报错，如下图 ![在这里插入图片描述](https://img-blog.csdnimg.cn/c1076ea4941c414b89bf4aecdf6a007e.png)
            
这时执行git pull              
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/4ab45a48bf264232afdd32c06d437304.png)           
           
提示有冲突，此时用vscode打开这个项目，明显看到vscode有个感叹号             
![在这里插入图片描述](https://img-blog.csdnimg.cn/b8b2c652409e4ad88bfc1a4c183a02ad.png)

打开这个文件，看到下图。有几个选项             
Accept Current Change   接受当前更改                
Accept Incoming Change  接受传入的更改              
Accept Both Change   接受这两种更改                 
Compare Changes   比较两种更改                
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/a6671acdf35a44f3a375cfd47e3f5d73.png)             

选择接受两种更改，保存                  
![在这里插入图片描述](https://img-blog.csdnimg.cn/08b18c2faef84adb977c24c0604d6bf9.png)
           
 之后再次add，再次commit，再次push               
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/f70d8576475e4cd39119fb7119d2e48c.png)                
                    
此时查看仓库，仓库代码已经是最新的了，也就是接受了两种更改后刚刚push的代码              
![在这里插入图片描述](https://img-blog.csdnimg.cn/ae7284a2e2424eb69d82e9b5626eaa7d.png)               
          
如果更改的不是同一行，更改的是不同文件，一个人更改了good.c文件，而我更改了new.php文件，此时add，commit，push也是会报错            
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/72cd31c756c8451f99d454fb214084d5.png)            
               
此时我执行git pull，会直接打开一个文件  MERGE_MSG（让你输入合并信息，并提示waiting for your editor to close the file，正在等待编辑器关闭文件）       
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/c05d12771a8a4753b35b07205e473eb3.png)            

且good.c文件也变成这个人更改后的good.c               
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/e56fbf7198b147c9bb4d695074614c9c.png)           

之后输入合并信息，关闭文件            

 ![在这里插入图片描述](https://img-blog.csdnimg.cn/c79450bf53ce44d981a3efe25ae2f505.png)                
 
这时git客户端提示            
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/6726ac85dbd84f40be414aa2096d907d.png)             

之后再次add，再次commit，再次push            
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/7c37bc1695a74fcda068650dfdc995c2.png)             

到gitee上查看             
 ![在这里插入图片描述](https://img-blog.csdnimg.cn/d14921f26fce4c5dab329d2aa0d8d49b.png)               

此时good.c和new.php都变成了最新的            
  
![在这里插入图片描述](https://img-blog.csdnimg.cn/36ea766de93e444c94ca1b2b6f6c5df4.png)                  
![在这里插入图片描述](https://img-blog.csdnimg.cn/2d7f965602b5414a91f45adeb139989b.png)              
