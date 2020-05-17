# Project3 : Buffer Manager
## Overview
##### Current disk based b+ tree has no buffer manager, So we need to implement this for performance.
##### This project is for single thread environment. No concurrency control via multithreading. 
![overview](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/3c836f2744c1da89fe6ea91b5a4ef894/overview.PNG)
**Notice : function dirty_on changed to flush_page_to_buffer**

## Implementation
#### Design policy
##### < LRU policy >  
1. I used **LRU clock algorithm**, because of the spatial cost in using linked list LRU. Clock algorithm may be little inaccurate, but has less spatial overhead. 
2. To maximize LRU policy, In searching matching buffer ( In case of confirm whether data is in buffer or not ), I adjust index to previous matching index. This will decrease search cost a lot.  
**When it comes to check buffer, search cost is in issue. To maximize spatial locality, I use new design**  
**< Existing method >**
![existed_buffer_check](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/bbac0be07c10edaab57882e6da38ffae/existed_buffer_check.PNG)
**< New method >**
![new_design](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/904b3fd02992c2a51b0dd1947b33cc3f/new_design.PNG)
3. Because this project is under **single thread environment** It has no pin count. It only uses reference bit.


#### Structure
![struct](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/214a8a6dc5b61c4857f35272f8803d11/struct.PNG)

Structure for buffer manager.
1. frame : Store page pointer using memcpy. Allocated dynamically before use.
2. table_id : Identify table number.
3. is_dirty : Check if it's necessary to flush when this buffer is evicted.
4. refbit : Check if this buffer is currently used. Used in clock algorithm.

#### Functions
- Modified functions(APIs) : existing functions have to be modified.
    1. open_db -> open_table : Open existing data file or create one if not existed. For handling multiple table
    2. insert : Add parameter table_id. For handling multiple table
    3. find : Add parameter table_id. For handling multiple table
    4. delete : Add parameter table_id. For handling multiple table

- New functions(API + subfunctions)  : new feature
    1. init_db : Allocate buffer pool by given number.
    2. open_table : Open existing or new file, and allocate table id.
    3. close_table : Close given table and flush to disk.
    4. shutdown_db : Close all tables and flush to disk.
    5. load_page_from_buffer : load page by given offset. If page is in buffer, load from buffer. If not, load from disk and save it to buffer.
    6. is_in_buffer : Check whether given page is in buffer pool or not. It has type. Type 1 means load : increase pin count. Type 0 means flush : decrease pin count. If pin count is under 0, set back to 0. ( Fro exception case )
    7. replace_page : Evict page by using LRU policy. If there is no page to evict, return -1. It means just load from disk or flush to disk. 
    8. dirty_on : Turn on dirty bit. If target page is not in buffer, Put it in to the buffer pool.

##### < Buffer managing function flow >  

**load_page_from_buffer function**
![load_from_page](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/1bb86a1d55590a70a88138f480c04016/load_from_page.PNG)  

**dirty_on function**
![drity_on](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/30fda31dd11ddf57716b1ef4aa476246/drity_on.PNG)  
    
#### Global variables
1. dbheader[10] : Modify existing global variable to store multiple table.
2. dbfile[10] : Modify existing global variable to store multiple table.
3. table_ids[10] : Modify existing global variable to store multiple table.
4. Buffer *buf_mgr : Represents buffer pool. Allocated dynamically in init_db function.
5. int buf_size :  Represents size of buffer pool
6. int clock_hand : Represents clock hand index. Used in replace_page function.
7. int target_buf : Represents previously used buffer. Used for reducing search cost.

## Result
** Because of virtual machine disk memory, I adjust test case size. I set buffer size to 5. Compare with no buffer situation, time is reduce. Thus performance is increased.**

### No Buffer
![No_buffer](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/a359370e4f46aeecf0ceceb8cf5d5663/No_buffer.PNG)
### Buffer Size : 5
![buffer_5](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/84bdd9d79b62537787966a9185f2c5c1/buffer_5.PNG)
### Graph
![graph](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/5e098995a3a9ebcf275524e08da5d6f7/graph.PNG)

## Issue report
1. In case of using buffer, increasing buffer size denoted increasing time. I think it is because of search cost in buffer. To check whether given page is in buffer, we have to search. I decrease this search time by using previously used index, not always start by index 0.
2. Trouble shooting : In case of using pointer, careful to just assign global pointer to local pointer or vise versa. Use **memcpy** to copy data.
3. Trouble shooting : Careful to free memory. In case of return dynamically allocated memory, we should free this out of the function. Unless, it will cause memory leak.