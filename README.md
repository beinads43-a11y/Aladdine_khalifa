# اذهب لمجلد الأداة
mkdir -p ~/ouargla_30 && cd ~/ouargla_30

# نسخ كل الملفات الحقيقية اللي اشتغلت معانا
cp /usr/local/bin/Evil-DZ ./ouargla_30
sudo cp -r /opt/beef ./beef
sudo cp /etc/bettercap/*.cap ./caplets/ 2>/dev/null || mkdir caplets

# إنشاء README أسطوري باسمك
cat > README.md << 'EOF'
