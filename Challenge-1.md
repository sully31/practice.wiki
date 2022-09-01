# **Busy intersection**

There is a busy intersection between two one-way streets: Main Street and 1st Avenue. Cars passing through the intersection can only pass through one at a time. When multiple cars arrive at the intersection at the same time, two queues can build up - one for each street. Cars are added to the queue in the order at which they arrive. Unfortunately, there is no traffic light to help control traffic when multiple cars arrive at the same time. So, the local residents have devised their own system for determining which car has priority to pass through the intersection:

- If in the previous second, no car passed through the intersection, then the first car in the queue for 1st Avenue goes first. 
- If in the previous second, a car passed through the intersection on 1st Avenue, then the first car in the queue for 1st Avenue goes first. 
- If in the previous second, a car passed through the intersection on Main Street, then the first car in the queue for Main Street goes first. 

Passing through the intersection takes 1 second. For each car, find the time when they will pass through the intersection. 

**Function Description**

Complete the function $getResult$ in the editor below. $getResult$ has the following parameters: 
- int arrival [n]: an array of $n$ integers where the value at index $i$ is the time in seconds when the ith car arrives at the intersection. If the arrival[i] = arrival[j] and $i$ < $j$, then car $i$ arrives before car $j$.
- int street[n]: an array of $n$ integers where the value at index $i$ is the street on which the ith car is traveling: 0 for Main Street and 1 for 1st Avenue.

**Returns:**

- int[n]: an array of $n$ integers where the value at index $i$ is the time where the $i$th car will pass through the intersection

**Sample 1**

arrival[] size n = 4

arrival = [0, 0, 1, 4]

street[] size n = 4

street = [0, 1, 1, 0]

Output = [2, 0, 1, 4]

**Explanation:**

At time 0, cars 0 and 1 want to pass through  the intersection. Car 0 is traveling on Main Street and car 1 is traveling on 1st Avenue. Because there was no car passing through the intersection on the previous second, car 1 has priority. At time 1, cars 0  and 2 want to pass through the intersection. Car 2 is traveling on 1st Avenue and at the previous second a car passed through on 1st Avenue, so car 2 passes through the intersection.

At time 2, car 0 passes through the intersection

At time 4, car  3 passes through the intersection.