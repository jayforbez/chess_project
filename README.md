# Python Chess Agents

A two-agent chess project featuring a custom game engine, Minimax search with Alpha-Beta pruning, a tkinter GUI, and a match harness.

## Team
*   **Partner A (Kemier_`#500001139`):** Built the engine wrapper (`engine/game.py`), the shared search (`search/minimax.py`), the Raider evaluation function (`agents/agent_a_raider.py`), and the match harness (`match/harness.py`).
*   **Partner B (Janae_`#620171986`):** Built the tkinter GUI (`gui/app.py`), the Fortress evaluation function (`agents/agent_b_fortress.py`), the reference agents, and the test suite (`tests/test_project.py`).

## Dependencies
*   Python 3.10+
*   `chess` (python-chess)
*   `pytest`

Install via: `pip install -r requirements.txt`
(Note: Linux users may need `sudo apt install python3-tk` for the GUI).
(Note: Match_report is written as an .md, all of which is located in the `docs` folder

## How to Run

**1. The GUI (Human vs Agent or Agent vs Agent):**
```bash
python -m gui.app
```

## AI declaration

This project was completed with the help of an AI assistant, Claude (Anthropic).
It was used as follows:

- **Planning:** turning the project plan into a task breakdown, a shared
  interface contract and skeleton code for each partner.
- **Code:** generating reference implementations that Partner B's files
  (GUI, The Fortress, reference agent, tests) were developed from, and
  suggesting fixes during integration and debugging.
- **Setup help:** instructions for Git, GitHub and running the project on
  Windows.

All code was run and tested by the partners, and all AI-generated material
was reviewed, edited and checked against our own code and match results.
The design of each agent's strategy, and responsibility for the final
submission, rest with the partners named above.
