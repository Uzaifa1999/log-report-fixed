Analyze the Apache access log located at /app/access.log.
Generate a JSON report named /app/report.json containing these fields :
total_requests = total number of log entries
unique_ips = total number of unique client IP addresses
top_path = the request path that appears most frequently

The output must be valid json and report should be saved as /app/report.json