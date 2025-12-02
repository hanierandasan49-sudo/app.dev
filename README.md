{
  "id": "demon_larry",
  "displayName": "Demon Larry",
  "type": "demon-cat",
  "appearance": {
    "baseColor": "#2f2f31",
    "eyeColor": "#c94438",
    "hornColor": "#7b3426",
    "wingInner": "#6b2f24",
    "silhouette": "cat-like, horns, bat-wings, fangs"
  },
  "stats": {
    "level": 1,
    "hp": 120,
    "mp": 40,
    "attack": 18,
    "defense": 10,
    "speed": 12
  },
  "abilities": [
    {
      "id": "scratch",
      "name": "Feral Scratch",
      "type": "physical",
      "power": 10,
      "cost": 0,
      "description": "Quick claw attack."
    },
    {
      "id": "wing_gust",
      "name": "Wing Gust",
      "type": "physical",
      "power": 8,
      "cost": 5,
      "description": "Strikes with wing gust, may push back."
    },
    {
      "id": "dread_bite",
      "name": "Dread Bite",
      "type": "dark",
      "power": 25,
      "cost": 12,
      "description": "Bite imbued with dark energy."
    }
  ],
  "ai": {
    "behavior": "aggressive",
    "tactics": "use scratch first, use dread_bite if hp < 70% or player slowed"
  }
}
