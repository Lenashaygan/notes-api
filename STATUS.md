cat > STATUS.md << 'EOF'
# STATUS

## کجا بودم
POST /notes و GET /notes/{id} با PostgreSQL کار می‌کند.

## قدم بعدی
تست با pytest، لیست یادداشت‌ها، حذف و ویرایش.

## دستور اجرا
docker start notes-db
cd ~/notes-api && source .venv/bin/activate
fastapi dev main.py
EOF