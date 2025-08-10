Kingfisher is a blazingly fast secret-scanning and live validation tool built in Rust. It combines Intel's hardware-accelerated Hyperscan regex engine with language-aware parsing via Tree-Sitter and ships with hundreds of built-in rules to detect, validate, and triage secrets before they reach production.
 
## What Kingfisher Adds
- Live validation via cloud-provider APIs
- Extra targets: GitLab repos, S3 buckets, Docker images, Jira issues, and Slack messages
- Compressed files: Supports extracting and scanning compressed files for secrets
- Baseline mode: ignore known secrets, flag only new ones
- Language-aware detection for ~20 languages
- Native Windows binary
 
## Key Features
- Performance: multithreaded, Hyperscan-powered scanning built for huge codebases
- Extensible rules: hundreds of built-in detectors plus YAML-defined custom rules
- Multiple targets: Git history, Docker images, Jira issues, Slack messages, AWS S3
- Baseline management: generate and track baselines to suppress known secrets
 
## Supported Targets
- [Local directories and Git repositories](https://github.com/mongodb/kingfisher/wiki/Usage#scanning-git-repositories)
- [GitHub and GitLab via their APIs](https://github.com/mongodb/kingfisher/wiki/Usage#scanning-hosted-git-services)
- [AWS S3 buckets](https://github.com/mongodb/kingfisher/wiki/Usage#scanning-s3-buckets)
- [Docker images and container archives](https://github.com/mongodb/kingfisher/wiki/Usage#scanning-docker-images)
- [Jira issues and projects](https://github.com/mongodb/kingfisher/wiki/Usage#scanning-jira-issues)
- [Slack messages and channels](https://github.com/mongodb/kingfisher/wiki/Usage#scanning-slack-messages)
 
## Documentation
- [Getting Started](https://github.com/mongodb/kingfisher/wiki/Getting-Started)
- [Usage](https://github.com/mongodb/kingfisher/wiki/Usage)
- Additional docs are located in the project's `docs/` directory.
 
## Business Value
- Prevent costly breaches
- Automate compliance
- Reduce noise, focus on real threats
- Accelerate dev workflows
 
## Benchmark Results
See [docs/COMPARISON.md](https://github.com/mongodb/kingfisher/blob/main/docs/COMPARISON.md) for runtime comparisons.
 
## License
Apache 2.0
