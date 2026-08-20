ได้ครับ ถ้าเอาเฉพาะ เครื่อง 2 — GitLab Server VM ตามกติกาที่ส่งมา ผมแนะนำให้จำคำสั่งเป็นชุดนี้ครับ
1. เช็กเครื่องและ Network
hostname
ip addr
ip route
เช็ก Internet:
ping -c 4 8.8.8.8
2. อัปเดต Ubuntu + เครื่องมือพื้นฐาน
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl git openssh-server ca-certificates tzdata perl nano
เช็ก SSH:
sudo systemctl status ssh
ถ้ายังไม่ทำงาน:
sudo systemctl enable --now ssh

3. GitLab
เช็กสถานะ:
sudo gitlab-ctl status
ดู log GitLab:
sudo gitlab-ctl tail
Restart:
sudo gitlab-ctl restart
ดู IP:
hostname -I
จากเครื่องตัวเองเปิด:
http://<IP-GITLAB>
ดูรหัสผ่าน root ครั้งแรก:
sudo cat /etc/gitlab/initial_root_password

4. GitLab Runner
ติดตั้ง:
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" -o script.deb.sh
sudo bash script.deb.sh

sudo apt update
sudo apt install -y gitlab-runner
เช็ก:
gitlab-runner --version
sudo systemctl status gitlab-runner
ควรเห็น:
Active: active (running)

5. SSH Port 2224 สำหรับ GitLab
ตรวจสอบว่า port เปิดอยู่:
sudo ss -lntp | grep 2224
ถ้ายังไม่ได้ตั้งค่า ต้องแก้:
sudo nano /etc/gitlab/gitlab.rb
ใส่:
gitlab_rails['gitlab_shell_ssh_port'] = 2224
จากนั้น:
sudo gitlab-ctl reconfigure

6. Firewall
ถ้าใช้ UFW:
sudo ufw allow 22/tcp
sudo ufw allow 2224/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status

7. ตรวจ GitLab SSH จากเครื่องตัวเอง
คำสั่งนี้ให้รันจากเครื่องของคุณ ไม่ใช่เครื่อง 2
ssh -T -p 2224 git@<IP-GITLAB>
แล้ว Clone:
git clone ssh://git@<IP-GITLAB>:2224/<group>/<project>.git

8. Git พื้นฐานที่ต้องจำ
หลัง clone แล้ว:
cd <project>
git status
git add .
git commit -m "update"
git push
สร้าง Branch:
git checkout -b feature-test
เปลี่ยน Branch:
git checkout main
Merge:
git merge feature-test

⭐ ชุดที่ผมแนะนำให้ท่องจริง ๆ
ถ้าพรุ่งนี้แข่งและให้จำคำสั่ง เครื่อง 2 ให้จำ 15 ตัวนี้ก่อน:
ip addr
hostname -I

sudo apt update
sudo apt upgrade -y

sudo gitlab-ctl status
sudo gitlab-ctl restart
sudo gitlab-ctl tail

gitlab-runner --version
sudo systemctl status gitlab-runner

sudo ss -lntp | grep 2224

ssh -T -p 2224 git@<IP-GITLAB>

git clone ssh://git@<IP-GITLAB>:2224/<group>/<project>.git
git add .
git commit -m "update"
git push
จุดสำคัญ: ในกติกาของคุณ git clone / git push เป็นงานจาก เครื่องตัวเอง → GitLab เครื่อง 2 ดังนั้นคำสั่ง Git เหล่านี้ไม่จำเป็นต้องรันบน VM เครื่อง 2 ครับ ส่วน gitlab-ctl, gitlab-runner, systemctl ให้รันบน เครื่อง 2.
