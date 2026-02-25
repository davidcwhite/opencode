---
name: streamlit
description: Streamlit app development best practices — structure, caching, session state, performance, and common pitfalls
---

## Execution Model

Streamlit reruns the entire script top-to-bottom on every widget interaction. Every design decision flows from this fact.

## App Structure

Name the entry point `streamlit_app.py`. Keep simple apps in one file.

Split when a file exceeds ~1000 lines:

```
my-app/
├── streamlit_app.py      # Entry point — UI code
├── app_pages/            # Page modules
│   ├── dashboard.py
│   └── settings.py
└── utils/                # Business logic (no st.* calls)
    ├── data.py
    └── api.py
```

- Never use `if __name__ == "__main__"` in Streamlit files.
- Keep `st.*` calls in UI files. Keep logic in `utils/` for testability.

## Multipage Apps

Prefer `st.Page` + `st.navigation` over the `pages/` directory convention — it gives explicit control over ordering and labels.

## Session State

Use `st.session_state` to persist data across reruns:

```python
# GOOD: Guard initialization
if "count" not in st.session_state:
    st.session_state.count = 0

# GOOD: Callback pattern
def increment():
    st.session_state.count += 1

st.button("Add", on_click=increment)
```

Widget state resets when navigating between pages. To preserve it, define shared widgets in the entry point file or use a prefixed session state key.

## Caching

```python
# Data loading/computation — serializable results
@st.cache_data(ttl="5m")
def load_data(path: str) -> pd.DataFrame:
    return pd.read_csv(path)

# Connections, models — non-serializable objects
@st.cache_resource
def get_db():
    return create_engine(DB_URL)
```

**Always** set `ttl` or `max_entries` to prevent unbounded memory growth:
- Real-time: `ttl="1m"` or less
- Reports: `ttl="5m"` to `ttl="15m"`
- Reference data: `ttl="1h"` or more

## Performance

**Fragments** — isolate reruns for self-contained UI sections:

```python
@st.fragment
def live_metrics():
    st.metric("Users", get_count())
    st.button("Refresh")

live_metrics()
```

**Forms** — batch multiple inputs into a single rerun:

```python
with st.form("filters"):
    start = st.date_input("Start")
    end = st.date_input("End")
    submitted = st.form_submit_button("Apply")
```

**Conditional rendering** — `st.tabs` and `st.expander` always render all content, even when hidden:

```python
# BAD: expensive_chart() runs even when tab is not visible
tab1, tab2 = st.tabs(["Light", "Heavy"])
with tab2:
    expensive_chart()

# GOOD: only runs when selected
view = st.segmented_control("View", ["Light", "Heavy"])
if view == "Heavy":
    expensive_chart()
```

## Testing

- Extract business logic into `utils/` and test with plain pytest.
- Use Playwright (available via MCP) for UI/integration testing.
- Pre-compute heavy aggregations outside the app (SQL, scheduled jobs).

## Anti-Patterns

| Avoid | Do Instead |
|---|---|
| Expensive computation without `@st.cache_data` | Cache all data loading and transformations |
| Unbounded caches (no `ttl` or `max_entries`) | Set explicit limits |
| `print()` for debugging | Use `st.write()` or `logging` |
| Business logic mixed into UI code | Extract to `utils/` modules |
| `st.tabs`/`st.expander` with expensive content | Use `st.segmented_control`/`st.toggle` with conditionals |

## When to Use

Load this skill when building or modifying Streamlit applications.
