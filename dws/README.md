# dws

管理钉钉产品能力(AI表格/日历/通讯录/群聊与机器人/待办/审批/考勤/日志/DI

## 安装

使用 GitHub CLI 安装：

```bash
gh skill install xuluoforcainiao/dws dws
```

## 使用

安装后，在 QoderWork 中提及或使用此 skill 时会自动激活。

你也可以通过以下方式手动触发：

```
请使用 dws skill 来帮我...
```

## 文件结构

```
dws/
├── SKILL.md          # Skill 定义（核心）
├── LICENSE
├── NOTICE
└── scripts/
    └── attendance_my_record.py
    └── attendance_team_shift.py
    └── bulk_add_fields.py
    └── calendar_free_slot_finder.py
    └── calendar_schedule_meeting.py
    └── calendar_today_agenda.py
    └── contact_dept_members.py
    └── import_records.py
    └── report_inbox_today.py
    └── todo_batch_create.py
    └── todo_daily_summary.py
    └── todo_overdue_check.py
    └── upload_attachment.py
```

## 更新日志

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.0.0 | 2026-05-21 | 初始发布 |

## 许可证

MIT

## 作者

[xuluoforcainiao](https://github.com/xuluoforcainiao)
