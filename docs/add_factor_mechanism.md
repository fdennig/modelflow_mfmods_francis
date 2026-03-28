# Add-factor mechanism internals

How C_D/C_X/C_A fix-dummy mechanism works, the post-solve calc_add_factor pipeline, equation spaces, and runtime accessibility of equation metadata.

## The fix-dummy mechanism (C_D / C_X / C_A)

Every behavioral equation tagged `<EXO>` or `<FIXABLE>` is normalized to:
```
C = (behavioral_rhs + C_A) * (1 - C_D) + C_X * C_D
```
- `C_D = 0`: behavioral equation active
- `C_D = 1`: C is pinned to C_X
- `C_A`: add-factor (calibration adjustment)
- Setting C_D and C_X in the dataframe before solving is sufficient; the `fix()` method is just a convenience wrapper

## Post-solve calc_add_factor pipeline

After the main solver converges, `model.__call__` runs `self.calc_add_factor(outdf, silent)` (modelclass.py:6390-6392).

### Build time
1. `modelnormalize.normal()` produces a `calc_add_factor` string per equation (e.g. `C_A = (C) - (0.6*DISP_Y)`)
2. `GrabMacroModel` wraps these as `FRML <CALC_ADD_FACTOR> ...` and appends to the model string
3. Model constructor separates them into `self.calc_add_factor_model` — a separate recursive model object (modelclass.py:263-271)

### Solve time (modelclass.py:6419-6434)
1. Checks which `_D` variables are non-zero (`select` boolean DataFrame)
2. Runs `self.calc_add_factor_model(outdf)` — evaluates all add-factor formulas using solved values
3. Uses `mask(select.values, calc_add_factordf)` to overwrite `_A` values **only where dummies are set**
4. Writes updated add-factors back into outdf

## Equation spaces — the add-factor is NOT always a level residual

The space depends on the original LHS form. All forms handled by `preprocess()` (modelnormalize.py:132-185):

| Original LHS | Preprocessed | Add-factor space | C_A formula pattern |
|---|---|---|---|
| `C = ...` | `C = ...` | Level | `C_A = C - (rhs)` |
| `DIFF(C)` / `D(C)` | `C - C(-1) = ...` | First-difference | `C_A = C - (rhs) - C(-1)` |
| `DLOG(C)` | `LOG(C) - LOG(C(-1)) = ...` | Log-difference | `C_A = LOG(C) - LOG(C(-1)) - (rhs)` |
| `LOG(C)` | `LOG(C) = ...` | Log-level | `C_A = LOG(C) - (rhs)` |
| `PCT_GROWTH(C)` | `100*(C/C(-1) - 1) = ...` | Percentage-point | `C_A = 100*C/C(-1) - (rhs) - 100` |
| `PCY(C)` | `100*(C/C(-4) - 1) = ...` | Pct-point (y-o-y) | `C_A = 100*C/C(-4) - (rhs) - 100` |
| `LOGIT(C)` | `LOG(C/(1-C)) = ...` | Log-odds | `C_A = LOG(C/(1-C)) - (rhs)` |

For DLOG equations, `C_A` is multiplicative in level space: `C = C(-1) * EXP(predicted_growth + C_A)`.

## Runtime accessibility of equation metadata

### What IS accessible on the model object:
- `mmodel.allvar['C']['frml']` — the normalized equation string (but NOT the original form)
- `mmodel.calc_add_factor_model.allvar['C_A']['frml']` — the add-factor formula (best indicator of space)
- `mmodel.calc_add_factor_model` — callable sub-model, can be run on any dataframe
- `mmodel.fix_dummy`, `mmodel.fix_add_factor`, `mmodel.fix_value`, `mmodel.fix_endo` — lists of the _D, _A, _X, and base variable names

### What is NOT accessible on the model object:
- The `original` equation (e.g. `DLOG(C) = 0.6 * X`) — only stored on `Normalized_frml` objects in `GrabMacroModel.all_frml`, lost once grab object goes out of scope
- The `preprocessed` form — same issue

### To identify equation space at runtime:
Inspect `mmodel.calc_add_factor_model.allvar['C_A']['frml']` and look for patterns:
- Contains `LOG(C)-LOG(C(-1))` → DLOG
- Contains `LOG(C)` without lag subtraction → LOG
- Contains `100*C/C(-1)` → PCT_GROWTH
- Contains `LOG(C/(1.0-C))` → LOGIT
- Plain `(C) - (rhs)` → level

### Recommended improvement:
Store `{frml.endo_var: frml.original for _, frml in grab.all_frml}` during model construction and attach to the model object, so the original equation form is available at runtime.

## Key file locations
- Normalizer: `.venv/lib/python3.12/site-packages/modelnormalize.py`
- Preprocessing (DLOG etc.): modelnormalize.py:132-185
- Model constructor (split calc_add_factor): `.venv/lib/python3.12/site-packages/modelclass.py:258-273`
- Post-solve calc_add_factor: modelclass.py:6419-6434
- Fix_Mixin (fix/unfix methods): modelclass.py:8151-8344
- GrabMacroModel: `.venv/lib/python3.12/site-packages/modelmacrograb.py`
