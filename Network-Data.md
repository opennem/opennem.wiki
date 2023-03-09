# Networks 

## NEM

The `NEM` is an Australian network that covers all states except Western Australia and the Northern Territory.

It operates on the `UTC+10` fixed offset timezone.

### NEM Regions 

It is divided into the following state regions:

| State | Code |
|:-|:-|
| New South Wales | `NSW1` |
| Queensland | `QLD` |
| Victoria | `VIC1` | 
| Tasmania | `TAS1`| 
| South Australia | `SA1` |

### NEM Intervals

 * Power dispatch intervals every `5 minutes
 * Dispatch price and trading intervals every `30 minutes`

Network data `trading_interval` networks have an offset some are at the start of the interval, while others measure at the end

OpenNEM convention is that `dispatch_interval` is the recorded measurement at the beginning of the interval

Instantaneous data is recorded at that interval timestamp. 