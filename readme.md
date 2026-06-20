# Dorjibari Load Test Performance Report

This repository contains the results and analysis of a **load testing session** performed on the Dorjibari system using HTTP requests.

The goal of this test was to evaluate system performance, stability, and scalability under high concurrent load.

---

## Project Overview

- **Project Name:** Dorjibari Load Test
- **Total Requests:** 300
- **Test Type:** Load / Stress Testing
- **Protocol:** HTTP Requests
- **Main Focus:** Response time, success rate, system stability under load

---

## Summary Results

| Metric           | Value                                    |
| ---------------- | ---------------------------------------- |
| Total Requests   | 300                                      |
| Success Requests | ~Low (early phase only)                  |
| Warning Requests | Very High                                |
| Failure Rate     | Not explicitly shown (mapped as Warning) |
| Stability        | Unstable under load                      |

---

## Key Observations

### 1. High Warning Rate

Most requests under higher load resulted in **Warning status**, indicating:

- System degradation under concurrency
- Possible timeouts or resource saturation
- Reduced reliability at peak load

---

### 2. Extreme Response Time Spikes

Some requests showed extremely high response times:

- 75,000+ ms range observed
- Significant latency spikes under load

This indicates serious performance bottlenecks in backend processing.

---

### 3. Performance Drop Under Load

- Early requests performed normally (Success)
- As concurrent requests increased:
  - Response time increased dramatically
  - System shifted from Success → Warning state

---

## Possible Root Causes

- Unoptimized database queries
- Missing or inefficient indexing
- Server CPU / RAM bottlenecks
- No caching layer (Redis or similar)
- Blocking synchronous API operations
- Lack of load balancing or scaling strategy

---

## Recommendations

### Backend Improvements

- Optimize slow APIs
- Reduce heavy database joins
- Add proper indexing
- Implement pagination for large datasets

### Infrastructure Improvements

- Enable load balancing
- Increase server capacity (CPU/RAM)
- Use horizontal scaling if possible

### Performance Optimization

- Add caching (Redis / Memcached)
- Introduce async processing for heavy tasks
- Use connection pooling

---

## Conclusion

The system is currently **not stable under high concurrent load**. While it performs well under low traffic, it degrades significantly when load increases, showing:

- High warning rates
- Extreme response time spikes
- Scalability issues

Immediate optimization is recommended before production-level scaling.

---

## Author

Load test analysis prepared for developer debugging and system optimization.

---

## Notes

This report is based on raw HTTP load test logs and should be used as a reference for performance tuning and backend optimization.
