Hello.

typedef enum { false, true } bool;
Arguments: n = window size; 


rcv:
//stats
int size_count /*every 100 MB*/, size_total;
int startTime;
int lastReportTime; //getTime() - lastReportTime

//receive
int ack;
bool bufferOffset; // offset is always 0 or n; use mod
message* buffer[2 * n]; // missingMsg = buffer + nack[i] + 1

//transferQueue
bool isBusy;
LinkedList ipQueue; //transfer queue



ncp:
//stats
int sizeCount /*every 100 MB*/, sizeTotal;
int startTime;
int lastReportTime; //getTime() - lastReportTime

//send
Sender Strategy:
message* buffer[2 * n];

//transferQueue

