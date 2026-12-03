Scenario: Find Most Common IP in Web Server Logs

Problem

Identify the IP address making the most requests to the web server by analyzing /home/admin/access.log.

Investigation & Resolution

Extracted the client IP column ($1), counted occurrences, and sorted them in descending order using a single pipeline:

awk '{print $1}' /home/admin/access.log | sort | uniq -c | sort -nr | head -n 10


(Alternative approach using intermediate files:)

awk '{print $1}' /home/admin/access.log > ip.txt
sort ip.txt | uniq -c | sort -nr | head -n 10 > common.txt


Verification

Inspected the top line of the output (head -n 1) to confirm the highest request count and corresponding IP address.
