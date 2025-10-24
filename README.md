# Hacker-simulator
# The Hacker simulator game
import tkinter as tk
import random
import string
import winsound
from datetime import datetime

FONT_SIZE = 14
COLUMNS = 80
CHARS = "01"

ALL_MISSIONS = {
    "wifi_school": "Взломать Wi-Fi сети 'SchoolNetwork'",
    "email_boss": "Получить доступ к почте boss@corp.com",
    "server_hack_1": "Взлом сервера gov.server.kz",
    "camera_access": "Получить доступ к веб-камере",
    "unlock_bios": "Взлом BIOS на удалённой машине",
    "install_keylogger": "Установить кейлоггер",
    "bank_hack": "Взломать банковскую систему HACK.BANK",
    "destroy_firewall": "Отключить фаервол 🔥",
    "crack_steam": "Взлом аккаунта Steam",
    "capture_microphone": "Перехват микрофона",
    "spoof_ip": "Подменить IP-адрес",
    "dns_spoof": "DNS-подмена",
    "fake_update": "Фейковое обновление Windows",
    "usb_worm": "Создание USB-червя",
    "bruteforce_ssh": "Bruteforce SSH",
    "ftp_sniff": "Снифинг FTP",
    "webdeface": "Подмена сайта",
    "ping_flood": "Ping-атака",
    "sql_inject": "SQL-инъекция",
    "decrypt_zip": "Взлом ZIP-архива",
    "decrypt_pdf": "Снять пароль с PDF",
    "instagram_breach": "Взлом Instagram",
    "darknet_task": "Задание с darknet",
    "ransomware": "Запуск ransomware",
    "hijack_browser": "Перехват трафика браузера",
    "spy_telegram": "Шпионаж в Telegram",
    "wifi_clone": "Клонирование Wi-Fi",
    "fake_antivirus": "Фейковый антивирус",
    "spoof_mac": "MAC-спуфинг",
    "overclock": "Разгон CPU",
    "mining_bot": "Установить майнер",
    "cmd_control": "Удалённый CMD-доступ",
    "bypass_admin": "Обход администратора",
    "python_shell": "Скрытая Python-оболочка",
    "deep_scan": "Сканирование сети"
}

def generate_password(length=12):
    return ''.join(random.choice(string.ascii_letters + string.digits) for _ in range(length))

def log_command(cmd, result):
    with open("logs.txt", "a", encoding="utf-8") as f:
        f.write(f"[{datetime.now()}] > {cmd}\n{result}\n\n")

class HackerApp:
    def __init__(self, root):
        self.root = root
        self.root.title("HACKER SIMULATOR")
        self.root.geometry("960x600")
        self.root.configure(bg="black")

        self.missions = ALL_MISSIONS
        self.current_mission = None
        self.drops = [0] * COLUMNS

        self.canvas = tk.Canvas(root, bg="black", highlightthickness=0)
        self.canvas.pack(fill=tk.BOTH, expand=True)

        self.console = tk.Text(root, bg="black", fg="lime", font=("Consolas", 12), height=6)
        self.console.pack(fill=tk.X, side=tk.BOTTOM)
        self.console.insert(tk.END, "👾 Введите команду:\n")

        self.entry = tk.Entry(root, bg="black", fg="lime", insertbackground="lime", font=("Consolas", 12))
        self.entry.pack(fill=tk.X, side=tk.BOTTOM)
        self.entry.bind("<Return>", self.handle_command)
        self.entry.focus()

        self.update_matrix()

    def update_matrix(self):
        self.canvas.delete("all")
        for i in range(COLUMNS):
            char = random.choice(CHARS)
            x = i * 12
            y = self.drops[i] * FONT_SIZE
            self.canvas.create_text(x, y, text=char, fill="lime", font=("Consolas", FONT_SIZE))
            if y > 600 or random.random() > 0.95:
                self.drops[i] = 0
            else:
                self.drops[i] += 1
        self.root.after(50, self.update_matrix)

    def handle_command(self, event=None):
        cmd = self.entry.get().strip()
        self.console.insert(tk.END, f"> {cmd}\n")
        self.entry.delete(0, tk.END)

        result = ""
        c = cmd.lower()

        if c.startswith("wifi "):
            result = f"[✓] Пароль от сети: {generate_password()}"
        elif c.startswith("email "):
            result = f"[✓] Пароль от почты: {generate_password()}"
        elif c == "install":
            result = "📦 Установка вируса завершена."
        elif c == "desktop_hack":
            result = "💻 Рабочий стол захвачен."
            self.fake_blackout()
        elif c == "start_mission":
            self.current_mission = random.choice(list(self.missions.keys()))
            result = f"🎯 Миссия начата: {self.missions[self.current_mission]}"
        elif c == "mission_status":
            if self.current_mission:
                result = f"🔍 Текущая миссия: {self.missions[self.current_mission]}"
            else:
                result = "❗ Нет активной миссии."
        elif c == "complete_mission":
            if self.current_mission:
                result = f"✅ Миссия '{self.missions[self.current_mission]}' завершена."
                self.current_mission = None
            else:
                result = "❌ Нельзя завершить миссию: нет активной."
        elif c in self.missions:
            result = f"[✓] {self.missions[c]} выполнено успешно."
        else:
            result = "❌ Неизвестная команда"

        winsound.Beep(800, 150)
        self.console.insert(tk.END, result + "\n")
        self.console.see(tk.END)
        log_command(cmd, result)

    def fake_blackout(self):
        top = tk.Toplevel(self.root)
        top.attributes("-fullscreen", True)
        top.configure(bg="black")
        tk.Label(top, text="💀 SYSTEM OVERRIDE 💀", fg="red", bg="black", font=("Consolas", 40)).pack(expand=True)
        self.root.after(3000, top.destroy)

root = tk.Tk()
app = HackerApp(root)
root.mainloop()
