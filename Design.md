typedef enum { false, true } bool;
Arguments: n = window size; 


rcv:
//stats
int size_count /*every 100 MB*/, size_total;
int startTime;
int lastReportTime; //getTime() - lastReportTime

//receive
int ack, nackEnd; //would not nack messages over nackEnd
int curr_ip; // current ip of sender
bool offset; // offset is always 0 or n; use mod
message* buffer[2 * n]; // missingMsg = buffer + nack[i] + 1
bool nack[2 * n];
  // send bool array, ack, offset back
  // somehow limit nacks by counter?

//transferQueue
bool isBusy;
node* head, tail; // LinkedList of ip transfer queue

    /** TODO
    1. open server with network params to expect messages
    for (;;) {
        2. listen to ncp, reply "Send Now!" or "Hold On!",
          and update LinkedList + isBusy
        3. listen to ncpMsg from curr_ip, updating buffer[]
        4. send ack and nack[n] back as rcvMsg
    }
    */


ncp:
//stats
int sizeCount /*every 100 MB*/, sizeTotal;
int startTime;
int lastReportTime; //getTime() - lastReportTime

//send
Sender Strategy:
message* buffer[2 * n];
  //send new msg whenever slide window, send all nacks
  	// somehow limit nacks by counter?
  //bit to indicate last message

//transferQueue

    /** TODO
    1. select host addr, port, etc. Select file to send
    2. send sendReqMsg with output filename to host
    3. halt if "Hold on!"; goto (4.) if "Send Now!"; try resend 10 times if no reply for TIMEOUT duration
    4. keep sending via buffer[2 * N] until the end, reporting stats
    5. report final stats and end
    */

