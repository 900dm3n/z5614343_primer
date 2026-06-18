# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) The edge case you identified
2) How you have accounted for this in your implementation

The edge case I handled is when a student is created without a mark. Since the specification says mark is optional, my backend allows the student to be created with mark as None. In the /stats endpoint, I only include integer marks when calculating count, average, minimum, and maximum. This prevents missing marks from breaking the statistics calculation or affecting the average incorrectly.