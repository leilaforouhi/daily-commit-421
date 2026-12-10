import json
from pathlib import Path
from datetime import date, timedelta

FILE = Path("plant_collection.json")


def load_data():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Error loading plant data.")
    return []


def save_data(data):
    FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def add_plant(data):
    name = input("Plant name: ").strip()
    species = input("Plant species: ").strip()

    if not name or not species:
        print("Plant name and species are required.")
        return

    try:
        interval = int(input("Watering interval in days: "))

        if interval <= 0:
            raise ValueError
    except ValueError:
        print("Invalid watering interval.")
        return

    if any(p["name"].lower() == name.lower() for p in data):
        print("This plant already exists.")
        return

    data.append({
        "name": name,
        "species": species,
        "interval": interval,
        "last_watered": date.today().isoformat(),
        "height_cm": 0.0,
        "history": []
    })

    save_data(data)
    print("Plant added successfully.")


def water_plant(data):
    if not data:
        print("No plants available.")
        return

    show_plants(data)

    try:
        index = int(input("Select plant number: ")) - 1

        if not 0 <= index < len(data):
            raise IndexError
    except (ValueError, IndexError):
        print("Invalid selection.")
        return

    today = date.today().isoformat()
    plant = data[index]

    plant["last_watered"] = today
    plant["history"].append(today)

    save_data(data)
    print(f"{plant['name']} has been marked as watered.")


def update_growth(data):
    if not data:
        print("No plants available.")
        return

    show_plants(data)

    try:
        index = int(input("Select plant number: ")) - 1

        if not 0 <= index < len(data):
            raise IndexError

        height = float(input("Current height in centimeters: "))

        if height < 0:
            raise ValueError

    except (ValueError, IndexError):
        print("Invalid input.")
        return

    data[index]["height_cm"] = height

    save_data(data)
    print("Plant growth updated.")


def show_plants(data):
    if not data:
        print("No plants registered.")
        return

    print("\n--- Plant Collection ---")

    for index, plant in enumerate(data, 1):
        print(
            f"{index}. {plant['name']} | "
            f"{plant['species']} | "
            f"Height: {plant['height_cm']} cm | "
            f"Last watered: {plant['last_watered']}"
        )


def show_care_alerts(data):
    today = date.today()
    alerts = []

    for plant in data:
        last_watered = date.fromisoformat(plant["last_watered"])
        next_watering = last_watered + timedelta(
            days=plant["interval"]
        )

        if next_watering <= today:
            alerts.append(plant["name"])

    print("\n--- Plant Care Alerts ---")

    if not alerts:
        print("All plants are on schedule.")
        return

    for name in alerts:
        print(f"Watering needed: {name}")


def show_statistics(data):
    if not data:
        print("No plant data available.")
        return

    total_waterings = sum(
        len(plant["history"]) for plant in data
    )

    average_height = sum(
        plant["height_cm"] for plant in data
    ) / len(data)

    tallest = max(data, key=lambda plant: plant["height_cm"])

    print("\n--- Plant Statistics ---")
    print(f"Total plants: {len(data)}")
    print(f"Total watering records: {total_waterings}")
    print(f"Average plant height: {average_height:.2f} cm")
    print(f"Tallest plant: {tallest['name']}")
    print(f"Height: {tallest['height_cm']} cm")


def main():
    data = load_data()

    while True:
        print("\n1. Add plant")
        print("2. Water plant")
        print("3. Update plant growth")
        print("4. View plant collection")
        print("5. View watering alerts")
        print("6. View statistics")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_plant(data)
        elif choice == "2":
            water_plant(data)
        elif choice == "3":
            update_growth(data)
        elif choice == "4":
            show_plants(data)
        elif choice == "5":
            show_care_alerts(data)
        elif choice == "6":
            show_statistics(data)
        elif choice == "7":
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
