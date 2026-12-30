# callbacks

`callbacks` shows which Rails callbacks run for a controller action or a model lifecycle, in order, and where each one was declared. It reads your Ruby files without booting Rails or running any of your code.

```text
$ callbacks 'Admin::RefundsController#create'
Admin::RefundsController#create
before_action
  1. authenticate_user!                 (ApplicationController:4)
  2. require_admin!                     (Admin::BaseController:7)
  3. set_current_tenant                 (TenantScoping:6)
  4. load_invoice                       (Admin::RefundsController:5, only: [:create])
  5. audit_high_value                   (Admin::RefundsController:6, if: :high_value?)
  x  verify_authenticity_token          [SKIPPED in Admin::BaseController:3]
after_action
  6. log_refund_audit                   (Admin::RefundsController:9)
  7. [macro] verify_same_origin_request (ApplicationController:2, protect_from_forgery)
```

## Build

You need [Blood](https://github.com/anomalyco/blood) 0.0.27 and Clang 16 or newer.

```sh
blood build -o callbacks
blood test
```

## Use

```sh
callbacks 'PostsController#create'          # one action
callbacks PostsController                   # every public action
callbacks Invoice --on update               # one model lifecycle
callbacks app/models/billing                # every class in a directory
callbacks --all --format summary            # the whole app, one line per chain
```

Find actions that can run without authentication. The command exits with 1 if there are any:

```sh
callbacks --controllers --missing authenticate_user! --unconditional --format plain
```

Check only the controllers changed on this branch. `--diff-filter=d` leaves out deleted files, which `callbacks` would report as not found:

```sh
git diff --name-only --diff-filter=d main -- app/controllers/ |
  callbacks --missing authenticate_user! --unconditional --format plain
```

`callbacks --help` lists every option.

## Read the output

| Mark | Meaning |
|---|---|
| `1.` | Runs, in this position |
| `-` | Registered, but `only:`, `except:` or `on:` rules it out here |
| `x` | Removed by a `skip_*` or `reset_callbacks` call |
| `?` | Something here may register or skip callbacks, but only running the code would tell |
| `[macro]` | Registered by a Rails macro such as `belongs_to ..., touch: true` |

Conditions such as `if: :admin?` are shown and never evaluated. By default `--missing` counts a guarded callback as present; add `--unconditional` to count it as missing.

Warnings go to standard error. **A `?` row or an "unresolved" warning means the chain may be incomplete**, so use `--strict` in CI to fail on them. `--strict` accepts Rails' own classes. It fails on other gems' classes and modules, because their callbacks are not visible.

**A clean `--strict` run is not proof.** Ruby can change callbacks in ways that no static reader sees, so do not make this your only check that authentication runs.

Class methods that a gem adds, such as Devise's `devise` or PaperTrail's `has_paper_trail`, are **not** reported, even with `--strict`. Any callbacks they register are missing from the output. The same goes for a gem method that is handed the class, such as `SomeGem.install(self)`.

Constants are looked up in `app/controllers`, `app/models` and `lib`. Add other directories, such as `app/helpers` or an engine, with `--load-path`.

## What is left out

Order and phases follow Rails 8.1. These callbacks run but are not listed, and `--strict` does not report them:

- The CSRF check that `default_protect_from_forgery` adds to every controller. Only a `protect_from_forgery` call in your code is listed.
- The hook every association has for saving new records. It is listed for `autosave: true` and `accepts_nested_attributes_for`.
- The callbacks of `belongs_to ..., default:`, `has_rich_text` and `has_secure_token`.
- Internal hooks Rails uses for its own bookkeeping, such as `around_save_collection_association`.

`has_secure_password` adds validations, which are not callbacks, so it is not listed. The parent's count for `counter_cache:` changes outside callbacks on create and destroy, so only `after_update` is listed.

Only methods written with `def`, `alias` or `alias_method` count as actions. Rails also accepts public methods made by `attr_reader` or `delegate`. When a plain module prepends another module and both define the same method, the list of actions can be wrong.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | `--missing` found a target, or `--strict` found something it could not resolve |
| 2 | Bad arguments, or a target that does not exist |
| 3 | A file that a target needs could not be read or parsed |
