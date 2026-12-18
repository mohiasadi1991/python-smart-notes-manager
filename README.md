import json
from pathlib import Path
from datetime import datetime

FILE = Path("notes.json")

def load_notes():
    if FILE.exists():
        try:
            return json.loads(FILE.read_text(encoding="utf-8"))
        except (json.JSONDecodeError, OSError):
            print("Could not read notes file.")
    return []

def save_notes(notes):
    FILE.write_text(
        json.dumps(notes, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def show_notes(notes):
    if not notes:
        print("\nNo notes found.")
        return

    for note in notes:
        print(f"\nID: {note['id']}")
        print(f"Title: {note['title']}")
        print(f"Category: {note['category']}")
        print(f"Created: {note['created']}")
        print(f"Content: {note['content']}")
        print("-" * 35)

def add_note(notes):
    title = input("Title: ").strip()
    content = input("Content: ").strip()
    category = input("Category: ").strip() or "General"

    if not title or not content:
        print("Title and content cannot be empty.")
        return

    note = {
        "id": max((n["id"] for n in notes), default=0) + 1,
        "title": title,
        "content": content,
        "category": category,
        "created": datetime.now().strftime("%Y-%m-%d %H:%M")
    }

    notes.append(note)
    save_notes(notes)
    print("Note added successfully!")

def search_notes(notes):
    keyword = input("Search keyword: ").strip().lower()

    results = [
        note for note in notes
        if keyword in note["title"].lower()
        or keyword in note["content"].lower()
        or keyword in note["category"].lower()
    ]

    show_notes(results)

def edit_note(notes):
    try:
        note_id = int(input("Enter note ID to edit: "))
    except ValueError:
        print("Invalid ID.")
        return

    for note in notes:
        if note["id"] == note_id:
            print("Leave a field empty to keep its current value.")

            title = input("New title: ").strip()
            content = input("New content: ").strip()
            category = input("New category: ").strip()

            if title:
                note["title"] = title
            if content:
                note["content"] = content
            if category:
                note["category"] = category

            save_notes(notes)
            print("Note updated!")
            return

    print("Note not found.")

def delete_note(notes):
    try:
        note_id = int(input("Enter note ID to delete: "))
    except ValueError:
        print("Invalid ID.")
        return

    for note in notes:
        if note["id"] == note_id:
            notes.remove(note)
            save_notes(notes)
            print("Note deleted!")
            return

    print("Note not found.")

def main():
    notes = load_notes()

    while True:
        print("\n===== SMART NOTES MANAGER =====")
        print("1. Add note")
        print("2. View all notes")
        print("3. Search notes")
        print("4. Edit note")
        print("5. Delete note")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_note(notes)
        elif choice == "2":
            show_notes(notes)
        elif choice == "3":
            search_notes(notes)
        elif choice == "4":
            edit_note(notes)
        elif choice == "5":
            delete_note(notes)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
