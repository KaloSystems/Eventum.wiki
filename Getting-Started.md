# Getting Started

## Prerequisites

- Eventum installed and running - `eventum.admin` permission or OP

---

## 1 — Create an event

```

/eventum create summer "Summer Event"

```

Eventum generates the folder structure automatically:

```

plugins/Eventum-Core/events/summer/ ├── event.json └── plugins/

```

---

## 2 — List events

```

/eventum list

```

---

## 3 — View event details

```

/eventum info summer

```

---

## 4 — Start the event

```

/eventum start summer

```

---

## 5 — Stop the event

```

/eventum stop summer

```

---

## 6 — Reload

```

/eventum reload summer

/eventum reload

```

> Running events are stopped automatically before reloading.

---

Next: [[Event Structure]]