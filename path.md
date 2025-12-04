Learn in 3 phases, based on chapter division. Foundations, distributed systems, and design. Alternate between read and summarize, and design/review using topics from active chapter.  

Phase 1 Foundations and core data models (6 weeks)  
Phase 2 Distributed systems (6 weeks)  
Phase 3 Batch, stream, and end-to-end architecture (10 weeks)  

Checkpoints  
End of phase-1:  
1. Explain reliability, scalability, maintainability in own words with metrics and design choices that affect each metrics  
2. Compare relational, document and graph data models. Justify which model is best choice for a given application  
3. Describe trade-offs between B-trees and LSM-trees, choose which storage engine family is preferred for write-heavy vs read-heavy workloads  
4. Distinguish between language-specific serialization formats (json/xml) and schema-based binary formats (avro, protobuf). Be able to outline a safe schema evolution strategy  

End of phase-2:  
TODO  

End of phase-3:  
TODO  

---  
Week 1  
Read chapter 1 'Reliable, Scalable and Maintainable applications'  
Write a one-page summary defining reliability, scalability and maintainability  
List 2 to 3 metrics for each ility, for a hypothetical cloud-native SaaS  
Sketch a simple microservice architecture (api gateway, service, database, cache, queue), explicitly annotate where each of the 3 goals is at risk  

Week 2  
Read chapter 2 'Data models and query languages'  
Design a data model for a social app. Produce 2 variations: relational and document-oriented. List pros/cons for evolutions, query flexibility and scaling  
For each model, present 3 to 5 key queries, like user feed, search, recommendations. Describe the right access option: sql, document api or graph query  
