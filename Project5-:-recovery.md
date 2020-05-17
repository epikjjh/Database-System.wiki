# Project5 : Recovery
## < Overview >
Implement transaction API that can support **'Atomicity'** and **'Durability'** using log manager.  
I implement this project only for update recovery.
<BR><BR>
![overview](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/81d0620b51b0baf0f4120ed2095eae78/overview.PNG)
(Picture from project specification slide)
<BR><BR>

## < Project Specification >
Implement ARIES based recovery.  
- Don't have to consider concurrency control since this project assumes that only single transaction would be working at given time
- Don't have to consider double wirte
- Checkpoint is not considered

### Specific goal
Implement & Revise these APIs.
1. int begin_transaction()  
    Allocate transaction structure an initialize it.  
    Return 0 if success, otherwise return non-zero value.  

2. int commit_transaction()  
    Return 0 if success, otherwise return non-zero value.  
    User can get response once all modification of transaction are flushed to a log file.  
    If user get successful return, that means your database can recover committed transaction agter system crash.  
    
3. int abort_transaction()  
    Return 0 if success, otherwise return non-zero value.  
    All affected modification should be canceled and return to old state.
    
4. int init_db(int buf_num)  
    Recovery before database initialization.

5. int open_table(char *pathname)  
    Limit the file name format as "DATA[NUM]"  
    Return value that indicates the table id should be NUM.  

6. int update(int table_id, int64_t key, char *value);
    Find the matching key and modify the value, where value size <= 120 Bytes.
    Retrun 0 if success, otherwise return non-zero value.

### Restriction
1. No force & Steal policy
2. Write Ahead Logging (WAL) protocol
3. Recovery when initializing DB
4. No nested transaction & Single thread : **It means there can be only one loser.**
5. When recovery is finished, must flush result.  

## < Implementation >
### Design issue
#### - About update
I modified insert API to write update API. Since inserting new value after deleting old value changes B+ tree structure, I changed **Leaf page** directly.  
First, check for the exception case : File is not open / Can't find value.  

      if(dbfile[table_id -1] == 0 || dbheader[table_id - 1].root_offset == 0 || find(table_id, key) == NULL){
          // Not found : matching key OR Empty tree case
          return -1;
      } 
 
After checking exception case, open the log file if it's not open yet.  
Then, access to proper Leaf page & change value.  

#### - Log structure
    typedef struct _LogRecord{
        struct{
            off_t lsn;              // End offset of a current log record.
            off_t prev_lsn;         // LSN of the previous log record.
            int xid;                // Indicates the transaction that triggers current log record.
            int type;               /* The type of current log record.
                                        BEGIN : 0
                                        UPDATE : 1
                                        COMMIT : 2
                                        ABORT : 3 */
            int table_id;           // Indicates the data file.
            int pnum;               // Page that contains th modified area.
            int offset;             // Start offset of the modified area within a page.
            int length;             // The length of modified area.
            char old_image[120];    // Old contents of the modified area.
            char new_image[120];    // New contents of the modified area.
        };
    }LogRecord;
I used fixed log record. Image's maximum size is 120 Byte since maximum value length is 120.  
Also old image's size is equal to new image's size. I use **strcpy** to change image, so this restriction is not a big issue.

### - Creating log record  
Given log structure, create proper type of log record while it is in need.  
// Create log record & push it into the buffer.  

    void create_log(int type, int table_id, int pnum, int offset, int length, char *old_image, char *new_image){
        LogRecord new_log;
        /* Create LOG */
        new_log.lsn = lsn; 
        new_log.prev_lsn = lsn - SIZE_LOG;
        new_log.xid = xid;
        new_log.type = type;
        new_log.table_id = table_id;
        new_log.pnum = pnum;
        new_log.offset = offset;
        new_log.length = length;
        if(old_image != NULL & new_image != NULL){
            strcpy(new_log.old_image, old_image);
            strcpy(new_log.new_image, new_image);
        }
        // Reinitialize lsn : fixed log record size ( 280 )
        lsn += SIZE_LOG;
        /* Push log into buffer */
        // If lgo buffer is full, flush some log records to log file.
        if(log_hand == SIZE_LOG_BUFFER){
            // Current program flush 10000 records.
            flush_log(SIZE_LOG_BUFFER / 3);
            fsync(log);
        }
        log_buf[log_hand++] = new_log;
    }
**Type : 0 for begin transaction / 1 for update / 2 for commit / 3 for abort**  
log_hand is global variable, indicating where to put next log into log buffer.  
log_buf is log buffer, I managed buffer's size to 30000. ( About 8MB )

#### - About Page LSN & LSN
I allocate page lsn to modified page during in update.  

        /* Set page's lsn */
        leaf_node.page_lsn = lsn  

Page lsn is a global variable, increasing 280 at once. ( Log record size : Fixed log record )  
lsn is allocated to log record during create_log function.  

#### - About Begin transaction  
In beginning of transaction, open log file if it's not yet open.  
Also, increase transaction id for distinguishing transactions.  
Finally, create log record type 0. It indicates start of transaction.  

#### - About Commit transaction  
In committing transaction, first create log record type 2.  
Then flush all log records in log buffer.
  
#### - About log flush 
Log flush is called for 4 situations.  
- Commit : In calling commit, must flush all log records.  
- Lack of size : If there are lack of log buffer memory, must flush some log records. I set flushing size to 1/3 of total log buffer size. ( 10000 log records )  
- Page eviction : In case of page eviction, log records must be flushed according to WAL protocol.  
- Abort : To roll back update operation, abort needs to access latest log file. So before roll back operation, I flushed all log records first.  

        // Flush log record ( in buffer ) into log file & Reorder buffer & Modify log_hand  
        void flush_log(int size){  
            int i = 0;  
            // Flush  
            for(i = 0; i < size; i++){
                lseek(log, log_buf[i].prev_lsn, SEEK_SET);
                write(log, log_buf + i, SIZE_LOG);
            }
            // Reorder buffer
            for(i = size; i < SIZE_LOG_BUFFER; i++){
                log_buf[i-size] = log_buf[i];
            }
            // Modify log_hand
            log_hand -= size; 
         }  
Must compact lasting log records in log buffer & change log_hand.  

#### - About Abort transaction  
1. Flush all log records first.  
2. Access to log file, notify latest begin_transaction record. ( Aborted transaction's begin )  
3. Do roll back.  
4. While doing roll back, must write compensation log records.  
5. After finishing roll back, create log record type 3.  
6. Finally flush all log records once again.  

While doing roll back, must change page_lsn to previous one also!

#### - WAL protocol
When page is evicted, must flush log records by WAL protocol. This is **applied only Leaf page**, since update operation is only for Leaf page. ( I only implemented recovery for Update query )  So I need to know which one is Leaf page.  
In replace_page function, I checked this.  

            // Check dirty bit.
            if(buf_mgr[clock_hand].is_dirty == 1){
                int page_lsn;
                // Before flush page, excute WAL protocol
                /* Current program only treats update for recovery which means treating modification of Leaf page */
                /* Exclude HeaderPage & InternalPage*/
                if(exclude_header()){
                    page_lsn = exclude_internal();
                    // Only for update query
                    if(page_lsn > 0){
                        execute_wal(page_lsn);
                    }
                }

**exclude_header** function, by using dbheader to know if it's header page.  
After checking this, check for internal page by using **exclude_internal** function.  
This function uses is_leaf bit to know whether if it's leaf page.  
If it is leaf page, return page lsn.  

#### - Recovery flow  
Recovery is done in initializing database. ( In init_db function )  
**Flow**  
![flow](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2015004248/uploads/035d5b200c6280ceb4edc31f19df3d17/flow.PNG)  
(picture from lecture slide)
<br><br/>
I use this 3 flow. Actually analysis phase is combined with redo phase.  
I use **Redo history & Undo loser policy.**  
1. Redo history  & Check loser  
    - Access log file, then redo all log records.  
    - While doing this, check loser by using Begin log / Commit log / Abort log  & start / end field.  
    - **I determine abort is winner, not loser**.  
    - If page_lsn > lsn, do not redo.

2. Undo loser  
    - If start > end, there is uncommitted or failure transaction. ( Loser ) : Must be undone.
    - **This project doesn't support nested transaction, so loser must be only one and located the end.**  
    - Starting by end of the log record, undo loser until the start of transaction.  
    - If page_lsn < lsn, do not undo.

3. After finishing recovery, flush all results and remove log file.