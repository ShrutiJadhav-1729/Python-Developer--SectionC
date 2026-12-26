# Python-Developer--SectionC- Set 04

# C01] Build balances and reject overdrafts

initial={"A":5,"B":2}
movements=[("A",-3),("B",-5),("C",4),
           ("A",-3),("C",-4)]

def apply_movements(
    initial: dict[str, int], movements: list[tuple[str, int]]
)  :

  new_balances = initial.copy()
  rejected_indices = []

  for i, d in movements:
    current_stock = new_balances.get(i, 0)
    new_stock = current_stock + d

    if new_stock < 0:
      rejected_indices.append((i, d))
      print(f"Rejected movement: {i} {d}")
    else:
      new_balances[i] = new_stock
      print(f"Applied movement: {i} {d}")
      return new_balances, rejected_indices

new_balances, rejected_indices = apply_movements(initial, movements)
print("New_balances:", new_balances)
print("Rejected_indices:", rejected_indices)
