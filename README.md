# 🏗️ quilt-cpp

> **Quilt in the language that wanted to be C, but with templates.** C++ is the language that took C and added *type theory*. Templates, variants, concepts, traits. When you express the Quilt cell model in C++, the cell kind lattice — the hierarchy of value cells, formula cells, listener cells, API cells — becomes a *compile-time* structure. The compiler sees it. The runtime is fast.

> **Status:** this repo is a design essay. There is no C++ code here yet, only the sketches below, and they have not been compiled or run.

<p align="center">
  <img src="assets/splash.png" alt="quilt-cpp: templates reveal the cell kind lattice" width="800">
</p>

<p align="center">
  <a href="#why-this-exists">Why</a> •
  <a href="#the-philosophy">Philosophy</a> •
  <a href="#what-works-crazy-well">What works</a> •
  <a href="#what-needs-crazy-workarounds">Workarounds</a> •
  <a href="#deeper-understanding">Deeper understanding</a>
</p>

[![license](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)
[![cpp](https://img.shields.io/badge/language-C%2B%2B--20-blue.svg)](https://en.cppreference.com)
[![templates](https://img.shields.io/badge/templates--compile--time-red.svg)](#)
[![variant](https://img.shields.io/badge/std--variant--type--safe-orange.svg)](#)

---

## ✦ Why this exists

C is the minimum viable cell. C++ is C with *type theory*. The C version of Quilt uses `void *` and a `kind` tag — runtime type erasure. The C++ version uses `std::variant` and templates — compile-time type erasure.

The cell kind lattice in Quilt is a hierarchy: `Cell` is the root. `ValueCell<T>`, `FormulaCell<T, Deps>`, `ListenerCell`, `APICell` are the children. Each kind has a different shape. Each shape is a different type. C++ lets you express this *as* a type hierarchy, with the compiler checking that you use each kind correctly.

When you put a `double` into a `ValueCell<int>`, the compiler rejects it. When you forget the dependencies of a `FormulaCell`, the compiler tells you. When you try to compute a `ListenerCell`, the compiler tells you that's nonsense. The cell kind lattice is no longer a runtime check; it's a compile-time guarantee.

This repo is the design for a polyformalism port of Quilt to C++. The same model, expressed in the language that wanted C's performance with type theory's safety. The polyformalism insight: **templates reveal the cell kind lattice as a compile-time structure. The compiler sees it. The runtime is fast.**

## ✦ The philosophy

The Quilt model is language-independent. A cell is a typed unit of state. A formula is a function over dependencies. A listener is a callback. A sheet is a graph. The polyformalism question is: *what does the model look like in a language that has *both* low-level control and high-level type theory?*

The C++ version emphasizes:

- **The cell kind lattice is a class hierarchy.** `class Cell` is the abstract base. `ValueCell<T>`, `FormulaCell<T, Deps>`, `ListenerCell` are concrete subclasses. The polyformalism insight: *the cell kind is a class, not a tag*.
- **`std::variant` for the cell value.** A `std::variant<int, double, std::string, JSON>` is the type-safe union of cell value types. The compiler enforces the alternatives.
- **`std::function` for the formula.** A formula is a `std::function<T(SheetContext)>`. It can be a lambda, a function pointer, a std::bind, or a callable struct. The polyformalism insight: *the formula is a callable; C++ has a type for that*.
- **Templates for compile-time dependency tracking.** `FormulaCell<double, Deps={"income", "expenses"}>` declares its dependencies in the type. The compiler can use this for optimization.
- **Concepts for cell kinds.** A concept `Formula` requires that a type have a `compute` method. The compiler can dispatch on concepts.

The polyformalism insight: **C++ is the language where the cell model can be *as typed as Pydantic* and *as fast as C*.** The polyformalism cost is template metaprogramming; the polyformalism benefit is the compiler checks everything.

## ✦ What works crazy well

### 1. The cell kind lattice as a class hierarchy

The cell kinds in C++ are not enum tags; they are classes. The compiler can dispatch on the class.

```cpp
class Cell {
public:
    virtual ~Cell() = default;
    virtual std::string kind() const = 0;
    virtual std::any value() const = 0;
};

template <typename T>
class ValueCell : public Cell {
    std::string path_;
    T value_;
public:
    ValueCell(std::string path, T value) : path_(std::move(path)), value_(std::move(value)) {}
    std::string kind() const override { return "value"; }
    std::any value() const override { return value_; }
    T& get() { return value_; }
};
```

`ValueCell<int>` and `ValueCell<double>` are different types. The compiler will not let you assign a `double` to a `ValueCell<int>`. The polyformalism insight: *the cell kind is a type, not a string*.

**Polyformalism insight:** the TypeScript version uses a discriminator string and a switch. The C++ version uses a class hierarchy and virtual dispatch. The C version uses a tag and a function pointer. The shapes are the same; the safety is different.

### 2. `std::variant` for the cell value

The cell value is a `std::variant` — a type-safe union. The compiler enforces that you handle all cases.

```cpp
using CellValue = std::variant<int, double, std::string, bool, JSON>;

class ValueCell : public Cell {
    std::string path_;
    CellValue value_;
public:
    ValueCell(std::string path, CellValue value) : path_(std::move(path)), value_(std::move(value)) {}
    std::any value() const override { return value_; }

    // Type-safe access
    template <typename T>
    T& as() {
        if (auto* p = std::get_if<T>(&value_)) return *p;
        throw std::bad_variant_access{};
    }
};
```

The polyformalism insight: *the cell value is a type-safe union; the compiler ensures you handle every type*.

**Polyformalism insight:** `std::variant` is C++'s answer to "the value could be one of several types." The cell model in every language is a tagged union. C++ has a type for that.

### 3. `std::function` for the formula

A formula is a `std::function<T(SheetContext)>`. It can be a lambda, a function pointer, a functor, anything callable.

```cpp
class FormulaCell : public Cell {
    std::string path_;
    std::vector<std::string> deps_;
    std::function<CellValue(const SheetContext&)> compute_;
public:
    FormulaCell(std::string path,
                std::vector<std::string> deps,
                std::function<CellValue(const SheetContext&)> compute)
        : path_(std::move(path)), deps_(std::move(deps)), compute_(std::move(compute)) {}

    CellValue compute(const SheetContext& ctx) const { return compute_(ctx); }
    const std::vector<std::string>& deps() const { return deps_; }
};

// Build a savings formula
FormulaCell savings{
    "savings",
    {"income", "expenses"},
    [](const SheetContext& ctx) -> CellValue {
        return std::get<double>(ctx.get("income")) - std::get<double>(ctx.get("expenses"));
    }
};
```

The polyformalism insight: *the formula is a callable; `std::function` is the type for callables*.

**Polyformalism insight:** in C, the formula is a function pointer. In C++, the formula is a `std::function`. The shapes are the same; C++ lets you use lambdas, captures, and overload sets.

### 4. Concepts for cell kinds

A C++20 concept can describe what a cell kind must have. The compiler can dispatch on concepts.

```cpp
template <typename T>
concept Formula = requires(T t, const SheetContext& ctx) {
    { t.compute(ctx) } -> std::same_as<CellValue>;
    { t.deps() } -> std::same_as<const std::vector<std::string>&>;
};

template <Formula F>
CellValue engine_evaluate(const F& formula, const SheetContext& ctx) {
    return formula.compute(ctx);
}
```

The polyformalism insight: *the formula kind is a concept; concepts are the language-level expression of "this type has these methods"*.

**Polyformalism insight:** in Julia, multiple dispatch is the formula kind. In C++, concepts are the formula kind. The polyformalism insight: *every typed language has a way to say "this type has these methods"; C++ calls it a concept*.

### 5. CRTP for the reactive engine

The Curiously Recurring Template Pattern (CRTP) lets the reactive engine be statically dispatched. No virtual call overhead.

```cpp
template <typename Derived>
class ReactiveEngine {
public:
    void evaluate(Cell& cell, const SheetContext& ctx) {
        auto& self = static_cast<Derived&>(*this);
        if (auto* formula = dynamic_cast<FormulaCell*>(&cell)) {
            cell.set_value(formula->compute(ctx));
            for (auto& listener : formula->listeners()) {
                evaluate(*listener, ctx);  // compile-time recursion
            }
        }
    }
};

class StandardEngine : public ReactiveEngine<StandardEngine> {
    // ... specialized engine
};
```

The polyformalism insight: *the reactive engine is a template; the recursion is in the type system*.

**Polyformalism insight:** CRTP is a C++-specific pattern that gives you static polymorphism. The cell model can be statically dispatched. The polyformalism insight: *the reactive engine can be in the type system, not in the runtime*.

## ✦ What needs crazy workarounds

### 1. Templates explode

A `FormulaCell<double, Deps={"income", "expenses"}>` is a different type from `FormulaCell<double, Deps={"income", "expenses", "tax"}>`. The compiler instantiates a new class for each. For a sheet with 1000 formulas, the compiler instantiates 1000 classes. Compile times can hit 30+ minutes for large sheets.

**Workaround:** Use type erasure for the dependency list. Store `std::vector<std::string>` instead of a `std::tuple<std::string, std::string>`. Lose the compile-time dependency check, gain the compile time.

**Insight gained:** compile-time type checking has a real cost. The polyformalism insight: *typed cells are a Pydantic idea; type-erased cells are a C/C++ idea; both are valid*.

### 2. Error messages are inscrutable

When a template fails to instantiate, the error message is 200 lines of "`std::tuple<...>::_Head` is not a member of `std::variant<int, double, ...>`". You will spend hours reading compiler output.

**Workaround:** Use `static_assert` with a clear message inside templates. Use `if constexpr` for compile-time branching. Use `std::is_same_v` to write your own type checks.

**Insight gained:** the compiler is your friend, but it is a verbose friend. The polyformalism insight: *the compiler is a partner in the cell model; the partnership requires communication*.

### 3. No native async

C++20 has coroutines, but they don't compose with the reactive engine the way async/await does in C#. The Quilt `api` cell (one that fetches from a URL) is awkward.

**Workaround:** Use `std::future` and `std::promise`. The formula returns a `std::future<CellValue>`, and the engine waits. Or use a third-party library like `cppcoro` or `Boost.Asio`.

**Insight gained:** the cell model needs a way to defer. Async/await is one way. Futures are another. The polyformalism insight: *the cell model is a future graph; C++ has futures, but the syntax is rough*.

### 4. The standard library is a maze

`std::variant`, `std::any`, `std::optional`, `std::function`, `std::tuple`, `std::invoke_result`, `std::is_invocable` — each one is a piece of the cell model. Knowing which one to use is a skill.

**Workaround:** Pick a "cell C++ style guide" and stick to it. The polyformalism insight: *C++ has all the pieces; you have to assemble them*.

**Insight gained:** C++ is a language of pieces. The cell model is built from those pieces. The polyformalism insight: *the cell model is the assembly; the standard library is the parts bin*.

## ✦ Deeper understanding

From thinking Quilt through in C++, the following insights emerge:

1. **Templates reveal the cell kind lattice as a compile-time structure.** The hierarchy of cell kinds is a class hierarchy. The dependencies of a formula are a type parameter. The compiler sees it. The polyformalism insight: *the cell model is what the type system looks like when it's also a runtime*.

2. **`std::variant` is the type-safe cell value.** A cell value can be one of several types. The compiler enforces the alternatives. The polyformalism insight: *the cell value is a discriminated union; `std::variant` is the type-safe discriminated union*.

3. **`std::function` is the type-safe formula.** A formula is a callable. C++ has a type for callables. The polyformalism insight: *the formula is a function; C++ has a type for functions*.

4. **Concepts are the language-level cell kinds.** A concept describes what a cell kind must have. The compiler dispatches on concepts. The polyformalism insight: *cell kinds are concepts; concepts are the language*.

5. **CRTP is the static reactive engine.** The reactive engine can be in the type system. The recursion is compile-time. The polyformalism insight: *the reactive engine can be a template; the runtime can be a compiler*.

6. **The polyformalism is about type theory.** Other languages reveal different facets. C++ reveals the *type-theoretic* facet. The polyformalism insight: *the cell model is a type system; C++ is the language that lets you write the type system*.

## ✦ Real-world scenarios

**⚡ High-frequency trading** — A trading system needs to recompute 10,000 option prices per second. The Quilt sheet is the pricing model. The cells are inputs. The formulas are Black-Scholes. CRTP makes the engine statically dispatched. The polyformalism insight: *the cell model is a dataflow graph; C++ makes the dataflow fast*.

**🧬 Scientific computing** — A genomics researcher needs to compute correlations over 1,000,000 SNPs. The Quilt sheet is the correlation matrix. `std::variant` holds the values. Templates specialize the formula. The polyformalism insight: *the cell model is a vectorized spreadsheet; C++ makes it compile-time vectorized*.

**🤖 Inference engine** — An LLM inference engine has a KV-cache as a Quilt sheet. The cells are attention heads. The formulas are the attention computations. The listeners are the sampling triggers. The polyformalism insight: *the cell model is the KV-cache; C++ is the language of inference engines*.

**📊 Type-safe data pipeline** — A data team builds a Quilt sheet for ETL. The cells are typed (`ValueCell<int>`, `ValueCell<std::string>`). The formulas are typed. The dependencies are typed. The polyformalism insight: *the cell model is a type-safe pipeline; C++ is the type system*.

## ✦ How it fits in the ecosystem

`quilt-cpp` is the **type-theoretic layer** of the Quilt polyformalism stack. The full set of 12 languages:

| Language | What it reveals | What needs workarounds |
|---|---|---|
| TypeScript (canonical) | Reactive evaluation is natural | Hides the state machine structure |
| **Tutor (1970)** | Multi-user cells are the default | No closures, no async, no nested data |
| **Pydantic-AI (Python)** | Type safety is the runtime contract | Async overhead, slow interpreter |
| **Mojo** | Cells are types, not values | Young language, moving target |
| **Julia** | The reactive engine is a type system | No first-class sheets, compile latency |
| **Chapel** | Cells are inherently parallel | Verbose syntax, small ecosystem |
| **COBOL** | Hierarchical cells map to divisions | No closures |
| **C** | The mathematical core | No type safety, manual memory |
| **C++ (this)** | Templates reveal the cell kind lattice as compile-time structure | Templates explode, inscrutable errors |
| C# | The enterprise-friendly version | Heavy runtime |
| Metal | GPU-evaluated cells | Host-device split |
| Swift | Actors = cell isolation | Verbose for simple sheets |

The C++ version is for the *type-theoretic performance* case — when you want Pydantic's safety with C's speed, and you're willing to pay the compile-time cost. The polyformalism insight: *C++ is the language that wanted Pydantic and C, and almost got it*.

## ✦ Why you should care

If you've ever wanted Pydantic's type safety with C's performance. If you've ever wanted the cell kind lattice to be a class hierarchy. If you've ever wanted the formula to be a `std::function` and the value to be a `std::variant`.

This is for you.

C++ is the language that says: the cell model is a type system. Type systems should be checked at compile time. Compilers should be the runtime. The polyformalism insight: *the cell model is a type system; C++ is the language that lets you compile it*.

For Quilt code that runs today, see [quilt](https://github.com/SuperInstance/quilt).

## ✦ License

Apache 2.0. See [LICENSE](./LICENSE).

---

**Templates reveal the cell kind lattice. Variants type-safe the value. Concepts are the language. CRTP makes the engine static. C++ is the type system.**
