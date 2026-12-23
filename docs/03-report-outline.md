# Outline report

Report viết bằng tiếng Anh theo format mẫu. Ghi chú tiếng Việt là nội dung cần viết.

## Front matter
- Abstract: tóm tắt vấn đề, giải pháp, kết quả
- Table of Contents
- List of Figures and Tables
- List of Abbreviations (if necessary)

## Introduction
- Motivation and Problem Statement: vì sao cần kiểm soát truy cập trong mạng doanh nghiệp nhỏ
- Research Objectives: phân vùng nội bộ, bảo vệ quản trị, lọc biên
- Research Scope: IP ACL (standard, extended) trong môi trường mô phỏng
- Research Methodology: thiết kế, mô phỏng, so sánh trước và sau
- Thesis Structure: các công việc cần làm để đạt mục tiêu

## Chapter 1. Overview and Related Work
- 1.1. Background and overview of the research topic: ACL trong an ninh mạng, least privilege, defense in depth
- 1.2. Problem definition and requirements: mô tả công ty, tài sản cần bảo vệ, yêu cầu bảo mật
- 1.3. Review of related studies and existing solutions: các tài liệu ở References, so sánh ACL với firewall
- 1.4. Research gaps and proposed approach: gắn từng rule với mối đe dọa và đánh giá cả giới hạn

## Chapter 2. Theoretical Background and Methodology / System Analysis and Design and Proposed Methodology
- 2.1. Fundamental theories and technologies: standard, extended, wildcard mask, thứ tự xử lý, implicit deny, stateless
- 2.2. Analysis of the research problem: mối đe dọa và ma trận truy cập
- 2.3. Proposed methods, algorithms, or system design: topology, địa chỉ IP, bảng rule, vị trí đặt ACL
- 2.4. Justification for the selected approach: vì sao chọn IP ACL

## Chapter 3. Implementation, Experiments and Evaluation
- 3.1. Development environment and tools: Cisco Packet Tracer, thiết bị mô phỏng
- 3.2. Implementation of the proposed solution: các bước triển khai từng lớp
- 3.3. Experimental setup and evaluation criteria: test case; đúng chính sách, không chặn nhầm, bộ đếm rule
- 3.4. Results and discussion: kết quả trước và sau khi áp ACL
- 3.5. Comparison with baselines or existing methods (where applicable): so với mạng không có ACL, khi nào cần firewall, IDS/IPS

## Conclusion
- Summary of the main achievements
- Fulfillment of the research objectives: đối chiếu từng mục tiêu
- Limitations: không kiểm tra nội dung gói, không theo dõi phiên, khó mở rộng
- Future research directions: firewall, IDS/IPS, tự động hóa quản lý rule

## References
- [RFC 2827 (BCP 38): Network Ingress Filtering](https://www.rfc-editor.org/info/rfc2827)
- [RFC 3704 (BCP 84): Ingress Filtering for Multihomed Networks](https://www.rfc-editor.org/info/rfc3704)
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
