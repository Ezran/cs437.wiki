Hello.

typedef enum { false, true } bool;
Arguments: n = window size; 


rcv:
//stats
int size_count /*every 100 MB*/, size_total;
int startTime;
int lastReportTime; //getTime() - lastReportTime

//receive
int ack, nackEnd; //would not nack messages over nackEnd
bool offset; // offset is always 0 or n; use mod
message* buffer[2 * n]; // missingMsg = buffer + nack[i] + 1
bool nack[2 * n];
  // send bool array, ack, offset back
  // somehow limit nacks by counter?

//transferQueue
bool isBusy;
node* head, tail; // LinkedList of ip transfer queue



ncp:
//stats
int sizeCount /*every 100 MB*/, sizeTotal;
int startTime;
int lastReportTime; //getTime() - lastReportTime

//send
Sender Strategy:
message* buffer[2 * n];
  //send new msg whenever slide window

//transferQueue

