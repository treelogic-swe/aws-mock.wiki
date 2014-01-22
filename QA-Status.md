### Functional Tests
Covers all the implemented interfaces - describeImages, runInstances, describeInstances, stopInstances, startInstances and terminateInstances. Integrated to CI also.
            
### Unit tests
Not available

### Lint Audits
Java code: Checkstyle for TLSWE's rules integrated in CI 
JavaScript code: Not available

### Load Tests
Passes at concurrency of ~150. And we found it fails with 'Stack Overflow' exception in case of larger concurrency thus a mandatoy improvement for threading model is required.

### Stress Tests
Not available

### Accessibility Audit
aws-sdk-java: pass
aws-sdk-javascript: pass
elasticfox 1.7: pass
eC2 command line tool: fail  

### Security Audit
Authentication is skipped for now in aws-mock.
