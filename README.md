# AI_generated_code_is_hot_
*No words needed! Tha code speaks to itself!*


```python

import sqlite3
from dataclasses import dataclass
from typing import List

# 🌟 1. The Data Model       <-- A classe PET. Note o Decorator @dataclass!! Sugar syntax!
@dataclass 
class CosmicPet:
    name: str
    species: str
    danger_level: int  # 1 (Cuddly) to 5 (Will eat your ship)   <--- Cuddle level 

# 🌟 2. The Engine 
class PettingZooDB:
    def __init__(self, db_name: str = ":memory:"):
        # Using an in-memory database so you can run this instantly
        self.conn = sqlite3.connect(db_name)
        self._setup()

    def _setup(self):
        """Builds the enclosure (table) if it doesn't exist."""                     
        with self.conn:
            self.conn.execute("""
                CREATE TABLE IF NOT EXISTS pets (
                    id INTEGER PRIMARY KEY,
                    name TEXT,
                    species TEXT,
                    danger_level INTEGER
                )
            """)

    def welcome_pet(self, pet: CosmicPet):
        """Adds a new pet to the database."""
        with self.conn:
            self.conn.execute(
                "INSERT INTO pets (name, species, danger_level) VALUES (?, ?, ?)",
                (pet.name, pet.species, pet.danger_level)
            )
        print(f"✨ Welcomed {pet.name} the {pet.species}!")

    def get_all_pets(self) -> List[CosmicPet]:
        """Retrieves the whole roster, packaged nto Python objects."""
        cursor = self.conn.execute("SELECT name, species, danger_level FROM pets")
        return [CosmicPet(*row) for row in cursor.fetchall()]

# 🌟 3. The Fun Part
def main():
    print("🚀 Booting up the Petting Zoo DB...\n")
    
    db = PettingZooDB()

    db.welcome_pet(CosmicPet("Barnaby", "Star-Pug", 1))
    db.welcome_pet(CosmicPet("Xerath", "Nebula Dragon", 5))
    db.welcome_pet(CosmicPet("Bloop", "Quantum Slime", 2))

    print("\n📋 Generating Inventory Report:\n")
    
    # Fetching and formatting the output
    roster = db.get_all_pets()
    
    print(f"{'PET NAME':<15} | {'SPECIES':<18} | {'DANGER LEVEL'}")
    print("-" * 50)
    for pet in roster:
        # Using stars to make the danger level pop
        danger_stars = "⭐" * pet.danger_level
        print(f"{pet.name:<15} | {pet.species:<18} | {danger_stars}")

if __name__ == "__main__":
    main()

```
<b>Output: </b>

<pre>
🚀 Booting up the Petting Zoo DB...

✨ Welcomed Barnaby the Star-Pug!
✨ Welcomed Xerath the Nebula Dragon!
✨ Welcomed Bloop the Quantum Slime!

📋 Generating Inventory Report:

PET NAME        | SPECIES            | DANGER LEVEL
--------------------------------------------------
Barnaby         | Star-Pug           | ⭐
Xerath          | Nebula Dragon      | ⭐⭐⭐⭐⭐
Bloop           | Quantum Slime      | ⭐⭐
  
</pre>

<br>

_Petting Zoo DB usa SQLite --  an in-memory FAST DB -- pra registrar PETs (Inter-galáticos)_

_Happy coding!_

_Long Live AI!! --  Claude Code(USA), DeepSeek(China) e todos os demais!...._

