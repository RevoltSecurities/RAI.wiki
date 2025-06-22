This page provides practical examples of how to use RAI for various cybersecurity and penetration testing scenarios.

## Basic Agent Examples

### Web Application Penetration Tester

```yaml
agents:
  - name: "web_pentest_agent"
    model: "openai"
    model-id: "gpt-4"
    apikey: "your-openai-api-key"
    role: "Expert web application penetration tester"
    description: "Specialized in identifying and exploiting web application vulnerabilities including SQL injection, XSS, CSRF, and authentication bypasses."
    instructions: |
      1. Analyze target web applications for common vulnerabilities
      2. Test for OWASP Top 10 vulnerabilities
      3. Perform manual and automated security assessments
      4. Generate detailed reports with proof-of-concept exploits
      5. Provide remediation recommendations
      6. Follow responsible disclosure practices
    think: true
```

### Network Security Scanner

```yaml
agents:
  - name: "network_scanner_agent"
    model: "gemini"
    model-id: "gemini-2.0-pro"
    apikey: "your-gemini-api-key"
    role: "Network security assessment specialist"
    description: "Expert in network reconnaissance, port scanning, service enumeration, and network vulnerability assessment."
    instructions: |
      1. Perform comprehensive network reconnaissance
      2. Identify open ports and running services
      3. Analyze network topology and architecture
      4. Detect potential security misconfigurations
      5. Generate network security reports
      6. Recommend network hardening measures
    think: true
```

### Social Engineering Specialist

```yaml
agents:
  - name: "social_eng_agent"
    model: "anthropic"
    model-id: "claude-3-5-sonnet"
    apikey: "your-anthropic-api-key"
    role: "Social engineering and phishing assessment expert"
    description: "Specialized in social engineering techniques, phishing campaign analysis, and human factor security assessments."
    instructions: |
      1. Analyze social engineering attack vectors
      2. Design phishing campaign scenarios
      3. Assess human factor vulnerabilities
      4. Create security awareness training materials
      5. Evaluate organizational security culture
      6. Provide social engineering defense strategies
    think: true
```

## Team Examples

### Comprehensive Penetration Testing Team

```yaml
teams:
  - name: "full_pentest_team"
    mode: "collaborate"
    model: "openai"
    model-id: "gpt-4"
    apikey: "your-openai-api-key"
    instructions: |
      Work together to perform comprehensive penetration testing:
      1. Coordinate reconnaissance activities
      2. Share findings and collaborate on attack vectors
      3. Combine expertise for complex exploitation scenarios
      4. Generate unified security assessment reports
      5. Provide comprehensive remediation recommendations
    members:
      - "web_pentest_agent"
      - "network_scanner_agent"
      - "social_eng_agent"
    success_criteria: "Complete security assessment with detailed vulnerability report and remediation plan"
    think: true
```

### Bug Bounty Hunting Team

```yaml
teams:
  - name: "bug_bounty_team"
    mode: "coordinate"
    model: "groq"
    model-id: "llama-3-70b-8192"
    apikey: "your-groq-api-key"
    instructions: |
      Coordinate bug bounty hunting activities:
      1. Divide target scope among team members
      2. Share vulnerability patterns and techniques
      3. Validate findings before submission
      4. Optimize for maximum bounty rewards
      5. Maintain ethical hacking practices
    members:
      - "web_pentest_agent"
      - "network_scanner_agent"
    success_criteria: "Identify and report valid security vulnerabilities for bounty rewards"
    think: true
```

## Tool Integration Examples

### Nmap Integration

```yaml
agents:
  - name: "nmap_agent"
    model: "openai"
    model-id: "gpt-4"
    apikey: "your-openai-api-key"
    role: "Network scanning specialist with Nmap integration"
    description: "Expert in network reconnaissance using Nmap and other scanning tools"
    instructions: "Use Nmap to perform network scans and analyze results"
    tools:
      - type: "stdio"
        name: "nmap_scan"
        params:
          command: "nmap"
          args: ["-sS", "-sV", "-O", "-p-", "{{target}}"]
    think: true
```

### Metasploit Integration

```yaml
agents:
  - name: "metasploit_agent"
    model: "anthropic"
    model-id: "claude-3-5-sonnet"
    apikey: "your-anthropic-api-key"
    role: "Exploitation specialist with Metasploit framework"
    description: "Expert in using Metasploit for vulnerability exploitation and post-exploitation"
    instructions: "Use Metasploit to exploit identified vulnerabilities and perform post-exploitation activities"
    tools:
      - type: "stdio"
        name: "msfconsole"
        params:
          command: "msfconsole"
          args: ["-q", "-r", "{{script}}"]
    think: true
```

### Custom Web Tool Integration

```yaml
agents:
  - name: "custom_web_agent"
    model: "gemini"
    model-id: "gemini-2.0-pro"
    apikey: "your-gemini-api-key"
    role: "Custom web security tool specialist"
    description: "Expert in using custom web security tools and APIs"
    instructions: "Use custom web tools for specialized security assessments"
    tools:
      - type: "sse"
        name: "custom_scanner"
        params:
          url: "http://localhost:8080/scan"
          headers:
            Authorization: "Bearer <auto-generated-token>"
            Content-Type: "application/json"
    think: true
```

**Note:** Bearer tokens for tool authentication are automatically generated by RAI. You don't need to manually create or manage them.

## Real-World Scenarios

### Scenario 1: Web Application Assessment

**Objective:** Perform a comprehensive security assessment of a web application

**Configuration:**
```yaml
agents:
  - name: "web_assessor"
    model: "openai"
    model-id: "gpt-4"
    apikey: "your-api-key"
    role: "Web application security assessor"
    description: "Comprehensive web application security specialist"
    instructions: |
      1. Perform automated and manual security testing
      2. Focus on OWASP Top 10 vulnerabilities
      3. Test authentication and authorization mechanisms
      4. Assess input validation and output encoding
      5. Check for sensitive data exposure
      6. Generate detailed security report
    think: true

teams:
  - name: "web_assessment_team"
    mode: "collaborate"
    model: "openai"
    model-id: "gpt-4"
    apikey: "your-api-key"
    instructions: "Collaborate to perform thorough web application security assessment"
    members:
      - "web_assessor"
    success_criteria: "Complete security assessment with vulnerability report and remediation plan"
```

**Usage:**
```bash
rai -cp web_assessment.yaml
```

### Scenario 2: Network Infrastructure Assessment

**Objective:** Assess network security posture and identify vulnerabilities

**Configuration:**
```yaml
agents:
  - name: "network_assessor"
    model: "groq"
    model-id: "llama-3-70b-8192"
    apikey: "your-api-key"
    role: "Network infrastructure security specialist"
    description: "Expert in network security assessment and infrastructure analysis"
    instructions: |
      1. Perform network reconnaissance
      2. Identify network topology and architecture
      3. Assess network segmentation and access controls
      4. Test for network-based vulnerabilities
      5. Analyze traffic patterns and anomalies
      6. Provide network security recommendations
    think: true
```

### Scenario 3: Social Engineering Assessment

**Objective:** Evaluate organizational susceptibility to social engineering attacks

**Configuration:**
```yaml
agents:
  - name: "social_engineer"
    model: "anthropic"
    model-id: "claude-3-5-sonnet"
    apikey: "your-api-key"
    role: "Social engineering assessment specialist"
    description: "Expert in social engineering techniques and human factor security"
    instructions: |
      1. Design social engineering attack scenarios
      2. Create phishing campaign materials
      3. Assess organizational security awareness
      4. Evaluate human factor vulnerabilities
      5. Develop security awareness training
      6. Provide social engineering defense strategies
    think: true
```

## Best Practices

### Security Considerations
1. **API Key Security:** Store API keys securely and never commit them to version control
2. **Ethical Usage:** Always obtain proper authorization before testing
3. **Data Protection:** Ensure sensitive data is handled appropriately
4. **Compliance:** Follow relevant security standards and regulations

### Performance Optimization
1. **Model Selection:** Choose appropriate models for your use case
2. **Cost Management:** Monitor API usage and costs
3. **Local Models:** Use local models for development and testing
4. **Caching:** Implement caching for repeated queries

### Configuration Management
1. **Version Control:** Use version control for configuration files
2. **Environment Separation:** Separate development and production configurations
3. **Backup:** Regularly backup your configuration files
4. **Documentation:** Document your agent and team configurations

## Advanced Examples

### Multi-Phase Attack Simulation

```yaml
teams:
  - name: "attack_simulation_team"
    mode: "coordinate"
    model: "openai"
    model-id: "gpt-4"
    apikey: "your-api-key"
    instructions: |
      Simulate a multi-phase attack:
      Phase 1: Reconnaissance and target identification
      Phase 2: Vulnerability assessment and exploitation
      Phase 3: Post-exploitation and lateral movement
      Phase 4: Data exfiltration simulation
      Phase 5: Cleanup and reporting
    members:
      - "recon_agent"
      - "exploit_agent"
      - "post_exploit_agent"
    success_criteria: "Complete attack simulation with detailed timeline and findings"
    think: true
```

### Compliance Assessment Team

```yaml
teams:
  - name: "compliance_team"
    mode: "collaborate"
    model: "anthropic"
    model-id: "claude-3-5-sonnet"
    apikey: "your-api-key"
    instructions: |
      Assess compliance with security standards:
      1. Evaluate against ISO 27001 requirements
      2. Check PCI DSS compliance
      3. Assess GDPR data protection measures
      4. Review SOC 2 controls
      5. Generate compliance gap analysis
    members:
      - "iso_assessor"
      - "pci_assessor"
      - "gdpr_assessor"
    success_criteria: "Complete compliance assessment with gap analysis and remediation plan"
    think: true
``` 