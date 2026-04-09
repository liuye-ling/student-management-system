# student_management_system.py
# 学生管理系统 - 控制台版
# 作者：刘叶凌
# 功能：增删改查、数据持久化（保存到文件）

import json
import os

# 数据文件路径
DATA_FILE = "students.json"

# 初始化数据文件
def init_data_file():
    if not os.path.exists(DATA_FILE):
        with open(DATA_FILE, "w", encoding="utf-8") as f:
            json.dump([], f, ensure_ascii=False, indent=2)

# 加载学生数据
def load_students():
    with open(DATA_FILE, "r", encoding="utf-8") as f:
         return json.load(f)

# 保存学生数据
def save_students(students):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(students, f, ensure_ascii=False, indent=2)

# 显示菜单
def show_menu():
    print("\n" + "="*30)
    print("      学生管理系统")
    print("="*30)
    print("1. 添加学生信息")
    print("2. 查询所有学生")
    print("3. 根据学号查询学生")
    print("4. 修改学生信息")
    print("5. 删除学生信息")
    print("6. 退出系统")
    print("="*30)

# 添加学生
def add_student():
    students = load_students()
    
    student_id = input("请输入学号：")
    # 检查学号是否已存在
    for s in students:
        if s["id"] == student_id:
            print("❌ 该学号已存在，添加失败！")
            return
    
    name = input("请输入姓名：")
    gender = input("请输入性别：")
    age = input("请输入年龄：")
    major = input("请输入专业：")
    
    student = {
        "id": student_id,
        "name": name,
        "gender": gender,
        "age": age,
        "major": major
    }
    
    students.append(student)
    save_students(students)
    print("✅ 学生信息添加成功！")

# 查询所有学生
def show_all_students():
    students = load_students()
    if not students:
        print("📭 暂无学生信息！")
        return
    
    print("\n" + "-"*60)
    print(f"{'学号':<12}{'姓名':<10}{'性别':<6}{'年龄':<6}{'专业':<20}")
    print("-"*60)
    for s in students:
        print(f"{s['id']:<12}{s['name']:<10}{s['gender']:<6}{s['age']:<6}{s['major']:<20}")
    print("-"*60)

# 根据学号查询学生
def search_student_by_id():
    student_id = input("请输入要查询的学号：")
    students = load_students()
    
    for s in students:
        if s["id"] == student_id:
            print("\n✅ 找到学生信息：")
            print(f"学号：{s['id']}")
            print(f"姓名：{s['name']}")
            print(f"性别：{s['gender']}")
            print(f"年龄：{s['age']}")
            print(f"专业：{s['major']}")
            return
    
    print("❌ 未找到该学号的学生！")

# 修改学生信息
def update_student():
    student_id = input("请输入要修改的学生学号：")
    students = load_students()
    
    for i, s in enumerate(students):
        if s["id"] == student_id:
            print("\n当前学生信息：")
            print(f"姓名：{s['name']}，性别：{s['gender']}，年龄：{s['age']}，专业：{s['major']}")
            
            # 允许修改的字段
            name = input(f"请输入新姓名（回车不修改，当前：{s['name']}）：") or s['name']
            gender = input(f"请输入新性别（回车不修改，当前：{s['gender']}）：") or s['gender']
            age = input(f"请输入新年龄（回车不修改，当前：{s['age']}）：") or s['age']
            major = input(f"请输入新专业（回车不修改，当前：{s['major']}）：") or s['major']
            
            students[i] = {
                "id": student_id,
                "name": name,
                "gender": gender,
                "age": age,
                "major": major
            }
            save_students(students)
            print("✅ 学生信息修改成功！")
            return
    
    print("❌ 未找到该学号的学生！")

# 删除学生信息
def delete_student():
    student_id = input("请输入要删除的学生学号：")
    students = load_students()
    
    for i, s in enumerate(students):
        if s["id"] == student_id:
            print(f"\n确认删除学生：{s['name']}（学号：{s['id']}）？")
            confirm = input("输入 Y 确认删除，其他取消：")
            if confirm.upper() == "Y":
                del students[i]
                save_students(students)
                print("✅ 学生信息删除成功！")
            else:
                print("❌ 取消删除！")
            return
    
    print("❌ 未找到该学号的学生！")

# 主函数
def main():
    init_data_file()
    while True:
        show_menu()
        choice = input("请输入您的选择（1-6）：")
        
        if choice == "1":
            add_student()
        elif choice == "2":
            show_all_students()
        elif choice == "3":
            search_student_by_id()
        elif choice == "4":
            update_student()
        elif choice == "5":
            delete_student()
        elif choice == "6":
            print("\n👋 感谢使用学生管理系统，再见！")
            break
        else:
            print("❌ 输入有误，请重新选择！")

if __name__ == "__main__":
    main()