---
name: solara
description: Solara reactive web app best practices — components, state management, hooks, testing, and common pitfalls
---

## Component Model

Components are decorated functions, not classes. UI is built by calling Solara widgets inside context managers:

```python
import solara

@solara.component
def UserCard(name: str, email: str):
    with solara.Card(f"User: {name}"):
        solara.Text(email)
        solara.Button("Edit", on_click=lambda: edit_user(name))
```

- One component per logical UI section.
- Accept data and callbacks as arguments (props).
- Keep components small and composable.

## State Management

**Global/shared state** — `solara.reactive()` at module level:

```python
user_count = solara.reactive(0)

@solara.component
def Counter():
    solara.Button(f"Count: {user_count.value}", on_click=lambda: user_count.set(user_count.value + 1))
```

**Component-local state** — `solara.use_state()` inside a component:

```python
@solara.component
def SearchBox():
    query, set_query = solara.use_state("")
    solara.InputText("Search", value=query, on_value=set_query)
```

**Bridging** — `solara.use_reactive()` to accept either a reactive variable or a plain value:

```python
@solara.component
def Toggle(value: solara.Reactive[bool] = None):
    reactive_value = solara.use_reactive(value, False)
    solara.Switch(label="Enabled", value=reactive_value.value,
                  on_value=reactive_value.set)
```

## Rules of Hooks

These rules are strict — violating them causes silent bugs:

1. **Top level only** — never call `use_state`, `use_reactive`, `use_effect`, or `use_memo` inside `if`, `for`, or `try` blocks.
2. **Same order every render** — hooks must execute in identical order across re-renders.
3. **Only in components** — hooks only work inside `@solara.component` functions.

## Layout

```python
@solara.component
def Page():
    with solara.AppLayout():
        with solara.Sidebar():
            NavigationMenu()
        with solara.Column():
            MainContent()
```

Key containers: `Column`, `Row`, `Card`, `AppLayout`, `Sidebar`, `Columns`, `ColumnsResponsive`.

## Multipage Apps

Directory-based routing — each `.py` file in `pages/` becomes a route:

```
my-app/
├── sol.py           # Entry point (or __main__.py)
└── pages/
    ├── home.py      # Route: /
    ├── settings.py  # Route: /settings
    └── about.py     # Route: /about
```

Each page module must define a `Page` component.

## Testing

Prefer headless tests (faster, more reliable than browser tests):

```python
import solara
import ipyvuetify as v

def test_click_counter():
    clicks = solara.reactive(0)

    @solara.component
    def ClickButton():
        solara.Button(f"Clicked: {clicks.value}",
                      on_click=lambda: clicks.set(clicks.value + 1))

    box, rc = solara.render(ClickButton(), handle_error=False)
    button = box.children[0]
    assert isinstance(button, v.Btn)
    assert button.children[0] == "Clicked: 0"
    button.click()
    assert clicks.value == 1
```

- Use `solara.render()` and inspect the widget tree.
- Use `rc.find(v.Btn)` to locate widgets in complex trees.
- Reserve browser/Playwright tests for custom frontend code or CSS.

## Anti-Patterns

| Avoid | Do Instead |
|---|---|
| `solara.reactive()` inside a component | Use `solara.use_state()` for local state |
| Mutating reactive variables during render | Mutate only in callbacks or `use_effect` |
| Hooks inside conditionals or loops | Always call hooks at the top level |
| Monolithic components (>50 lines) | Break into smaller, composable components |
| Browser tests for pure logic | Use headless `solara.render()` tests |

## When to Use

Load this skill when building or modifying Solara applications.
