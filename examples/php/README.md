# PHP example

Requires PHP 7.4+ with the cURL extension.

```bash
export CHECKNUMBER_API_KEY="YOUR_API_KEY"
php imessage_checker.php   # reads numbers.txt (one E.164 number per line)
```

Submits to `POST /v1/tasks` (`task_type=imessage`), polls `POST /v1/gettasks`, downloads results. Full docs: https://docs.checknumber.ai/imessage-bulk-number-checker
