# Raft 笔记

- 每个 term 最多一个 leader
- 日志复制到多数派才算提交
- 脑裂靠 term 和投票约束避免
