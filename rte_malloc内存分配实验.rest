#rte_malloc内存分配实验
##相关命令
   dmidecode|grep -P -A5 "Memory\s+Device"|grep Size|grep -v Range
   
##实验1
  1.修改l2fwd
	rte_eal_init之后，添加代码
size_t t2 = (size_t)1024*1024*512*6;//5则为2.5G 6则为3G 8则为4G 
`
	
        void *p0 = rte_malloc_socket("BIG", t2 , 64, 0); 
        if(!p0)
	{ 
		printf("3G -- error:%d\n",__LINE__);      
		return -1;                                
	} 
 
`
	
 >每页2MB，每个cpu分配**5192**页即每个cpu分配10G 共7个8G内存条 2个4G内存

|memsize(GB)|result|
|-----------|-------:|
|3.5|yes|
|4|no|	


 >每页2MB，每个cpu分配**2596**页即每个cpu分配5G 共7个8G内存条 2个4G内存

|memsize(GB)|result|
|-----|-------:|
|3.5|yes|
|4|no|	

 >每页2MB，每个cpu分配5192页即每个cpu分配10G  共8个8G内存条

|memsize(GB)|result|
|-----|-------:|
|3.5|yes|
|4|no|	

##实验2
   将每页大小修改为1G后，无法设置大页
   default_hugepagesz=1G hugepagesz=1G hugepages=4