# Project4 : Join
## < Overview >
This project's goal is to implement a JOIN operation with maintaining maximum memory usage  
This project is for single thread environment. No concurrency control via multi threading.   

![overview](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/f8163ddd6d8918f8772d208af4dbfd09/overview.PNG)

<BR><BR>

## < Project Specification >
Join operation takes two table IDs.  
**Join : natural join operation based on the same key.**

### Specific goal
Implement new function : **int join_table(int table_id_1, int table_id_2, char *pathname)**  
- Do natural join with given two tables and write result table to the file using given pathname.  
- Return 0 if success, other wise return non-zero value.
- Two tables should have been opened earlier.  

### Desired result
- The result of join_table(a,b) should be written when the command returns successfully.
- Result file format should contain a line of **"a.key,a.value,b.key,b.value"** where each items are separated by comma. ( a.key == b.key )
- Each line should be **sorted** by the same key in **increasing order.**

### Restriction
- Can use a memory region that buffer manager maintains and should not use another memory area. 
- It means, **do not use dynamic memory allocation**  

<BR><BR>

## < Implementation >
### Flow chart
![flowchart](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/c9ac3fbddf4c6e15e5569e43af41b493/flowchart.PNG)

### Design issue
#### - Specific flow
1. Retrieve table information & Open file where result will be written  

    First of all, open file where result will be written. : fopen(pathname, "wt")   

    After that we need table information : number of records ( keys ), minimum and maximum key. These information will be used to maximize memory usage and to reduce total time. Retrieving table information is done in **void table_info(int table_id, uint64_t *num_keys, uint64_t *min_key, uint64_t *max_key)** function. 
 
    In this function, load first leaf page via root & header page. Then using right sibling offset, move leaf page to right until rightmost page ( Right sibling offset : 0 ). Table information is renewed during this procedure. <BR><BR>
2. Handling exception case & balancing start point  
    To reduce total time, handling exception case & balancing start point is needed.  
    When there is **no common range**, ( Case 1 : table 1's maximum key is smaller than table 2's minimum key. Case 2 : table 1's minimum key is larger than table 2's maximum key ) just return.   
    "Balancing start point" means **cut off uncommon region** until another table's start point ( key ). This is divided into two situation. I use **find_leaf** to cut off useless region  
    Case 1 : table 1's minimum key is smaller than table 2's minimum key. -> Need to cut off table 1's uncommon region until table 2's minimum key.  
    Case 2 : table 1's minimum key is larger than table 2's minimum key. -> Need to cut off table 2's uncommon region until table 1's minimum key. <BR><BR>
3. Do sort-merge join : This will be explained below <BR><BR>
4. Write result in text format  
    I use **fprintf** to write result. Result is written line by line.

#### - Join policy
- Why sort-merge join?  
    Result should be sorted in increasing order, and B+ tree index has sorted key. So I decided to use sort-merge join.

- About sort-merge join  

**Code**  

     while((comp_sib_1 != 0 || comp_num_1 != leaf_1.num_keys) && (comp_sib_2 != 0 || comp_num_2 != leaf_2.num_keys)){
            /* Compare & produce result */
            comp_key_1 = LEAF_KEY(&leaf_1, comp_num_1);
            comp_key_2 = LEAF_KEY(&leaf_2, comp_num_2);
        
            // Compare
            while(comp_key_1 < comp_key_2){
                // Advance table 1
                comp_num_1++;
                // Case : Change table1's leaf page
                if((comp_num_1 == leaf_1.num_keys) && (comp_sib_1 != 0)){
                    // Update leaf page
                    load_page_from_buffer(table_id_1, comp_sib_1, (Page*)&leaf_1);
                    // Update sibling offset
                    comp_sib_1 = leaf_1.sibling;
                    // Reinitialize
                    comp_num_1 = 0;
                }
                // Terminate comdition
                if(comp_sib_1 == 0 && comp_num_1 ==  leaf_1.num_keys){
                    return 0;
                }
                // Update compare key
                comp_key_1 = LEAF_KEY(&leaf_1, comp_num_1);
            }
            while(comp_key_1 > comp_key_2){
                // Advance table 2
                comp_num_2++;
            
                // Case : Change table2's leaf page
                if((comp_num_2 == leaf_2.num_keys) && (comp_sib_2 != 0)){
                    // Update leaf page
                    load_page_from_buffer(table_id_2, comp_sib_2, (Page*)&leaf_2);
                    // Update sibling offset
                    comp_sib_2 = leaf_2.sibling;
                    // Reinitialize
                    comp_num_2 = 0;
                }
                // Terminate comdition
                if(comp_sib_1 == 0 && comp_num_1 == leaf_1.num_keys){
                    return 0;
                }
                // Update compare key
                comp_key_2 = LEAF_KEY(&leaf_2, comp_num_2);
            }
            /* Produce */
            // Notice that two tables are on unique key condition.
            fprintf(r_fp, "%" PRIu64 ",%s," "%" PRIu64 ",%s\n", comp_key_1, LEAF_VALUE(&leaf_1, comp_num_1), comp_key_2, LEAF_VALUE(&leaf_2, comp_num_2));
            /* Advance each key */
            // Update compare number
            comp_num_1++;
            comp_num_2++;
            // Case : Change table1's leaf page
            if((comp_num_1 == leaf_1.num_keys) && (comp_sib_1 != 0)){
                // Update leaf page
                load_page_from_buffer(table_id_1, comp_sib_1, (Page*)&leaf_1);
                // Update sibling offset
                comp_sib_1 = leaf_1.sibling;
                // Reinitialize
                comp_num_1 = 0;
            }
            // Case : Change table2's leaf page
            if((comp_num_2 == leaf_2.num_keys) && (comp_sib_2 != 0)){
                // Update leaf page
                load_page_from_buffer(table_id_2, comp_sib_2, (Page*)&leaf_2);
                // Update sibling offset
                comp_sib_2 = leaf_2.sibling;
                // Reinitialize
                comp_num_2 = 0;
            }
            // Update compare key : Done in first part of loop
        }

**Flow**  
Termination condition : One of two tables reaches end ( Rightmost sibling & search whole of rightmost leaf page's keys ).
1. Retrieve two table's key by using LEAF_KEY macro function.  If key reaches end of leaf page, move next leaf page by using right sibling offset. If current leaf page is rightmost, just return.  
2. Compare two key, and increase until they are same. No need to set mark because they are **both unique keys.**
3. If two keys are same, produce result. 
4. Increase both key. If key reaches end of leaf page, move next leaf page by using right sibling offset. If current leaf page is rightmost, just return.
<BR><BR>

## < Test & Result >
### Test code ( Main )
I wrote my own test code. Test code follows below.  

    #include <stdio.h>
    #include <stdlib.h>
    #include <fcntl.h>
    #include <unistd.h>
    #include <sys/types.h>
    #include <inttypes.h>
    #include "bpt.h"
    #include "file.h"
    #include <string.h>
    #include <time.h>
    void input_table(int table_num, uint64_t start, uint64_t end, uint64_t jump, char *input_value);
    void check(int table_num, uint64_t size);
    // MAIN
    int main( int argc, char ** argv ) {
        char input_value_1[SIZE_VALUE], input_value_2[SIZE_VALUE];
        uint64_t start, end, jump;
        int table_1 = 0, table_2 = 0;
        time_t start_t, end_t;
        printf("Welcome to join test\n");
        init_db(5);
    
        /* Prepare database : table 1 */
        table_1 = open_table("table1.db");
       
        printf("Start / End / Jump / Each value for table 1 : ");
        scanf("%" PRIu64 " %" PRIu64 " %" PRIu64 " %s", &start, &end, &jump, input_value_1);
        input_table(table_1, start, end, jump, input_value_1);
        close_table(table_1);
        /* Prepare database : table 2 */
        table_2 = open_table("table2.db");
        printf("Start / End / Jump / Each value for table 2 : ");
        scanf("%" PRIu64 " %" PRIu64 " %" PRIu64 " %s", &start, &end, &jump, input_value_2);
        input_table(table_2, start, end, jump, input_value_2);
        close_table(table_2);
        /* Reopen two table and start join */
        table_1 = open_table("table1.db");
        table_2 = open_table("table2.db");
        /* Join */
        start_t = clock();
        join_table(table_1, table_2, "result.txt");    
        end_t = clock();
        /* Print result time */
        printf("Result time : %f\n", (float)(end - start)/(CLOCKS_PER_SEC));
        close_table(table_1);
        close_table(table_2);
        /* Remove database file */
        remove("table1.db");
        remove("table2.db");
	    return EXIT_SUCCESS;
    }
    void input_table(int table_num, uint64_t start, uint64_t end, uint64_t jump, char *input_value){
        uint64_t i;
        if(jump < 0 || start > end){
            printf("Fail!\n");
            return;
        }
        for(i = start; i <= end; i += jump){
            insert(table_num, i, input_value);
            if(jump == 0){
                i++;
            }
        }
    }
    void check(int table_num, uint64_t size){
        uint64_t i;
        for(i = 0; i < size; i++){
	        find_and_print(table_num, i);
        }
    }
### Explanation & Flow
- Using input_table function, test tables are set. Each argument table_num, start, end, jump, input_value means table id, number of start key, number of end key, jumping number, each key's value. By adjusting these values, you can make various test situation.  

Test code's flow is shown below.  
1. Generate each table by using user input.  
2. Do join  
3. Remove each table's database file for convenience.  

### Test case
Default Normal condition : Same number of keys.  
1. Table 1's number of keys is smaller than Table 2's. & Table 1's maximum key is smaller than Table 2's  
2. Table 1's number of keys is smaller than Table 2's. & Table 1's maximum key is larger than Table 2's  
3. Table 1's number of keys is larger than Table 2's. & Table 1's maximum key is smaller than Table 2's  
4. Table 1's number of keys is larger than Table 2's. & Table 1's maximum key is larger than Table 2's  

### Result
- Test condition : Number of buffer is 5, each test's number of keys is set to 2^15 ( smaller table ) / 2^16 ( larger table ).

0. Normal condition : Same number of keys.  
![case0](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/f4896ee81095530c4ea4c772864f545d/case0.PNG)<BR>
1. Table 1's number of keys is smaller than Table 2's. & Table 1's maximum key is smaller than Table 2's  
![case1](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/2e18f4b10ee2a416b61ff7a61f42cfba/case1.PNG)<BR>
2. Table 1's number of keys is smaller than Table 2's. & Table 1's maximum key is larger than Table 2's  
![case2](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/4b6377846792ea7c3ba79465c5933dc2/case2.PNG)<BR>
3. Table 1's number of keys is larger than Table 2's. & Table 1's maximum key is smaller than Table 2's  
![case3](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/17884eadc741aaa400c59b3136c1f13b/case3.PNG)<BR>
4. Table 1's number of keys is larger than Table 2's. & Table 1's maximum key is larger than Table 2's  
![case4](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/d2e4bb793c4e96c0944c3b64199d4e9e/case4.PNG)<BR>

### Result Graph
To make comparison, I made two test set and plot the result.  Each test case in test set is equal as before.
1. Number of buffer is 5, each test's number of keys is set to 2^15 ( smaller table ) / 2^16 ( larger table )  
2. Number of buffer is 5, each test's number of keys is set to 2^19 ( smaller table ) / 2^20 ( larger table )  
![graph](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/b0f3a663c22e8b4ec3edcc040aad1835/graph.PNG)