add_library(
  kernel
  OBJECT
  level.cpp
  expr.cpp
  expr_eq_fn.cpp
  for_each_fn.cpp
  replace_fn.cpp
  abstract.cpp
  instantiate.cpp
  local_ctx.cpp
  declaration.cpp
  environment.cpp
  type_checker.cpp
  init_module.cpp
  quot.cpp
  inductive.cpp
  trace.cpp
)

if(KERNEL_COVERAGE)
  # Clang leaves system headers out of coverage, so treat every header except the kernel's as one.
  target_compile_options(kernel PRIVATE -fprofile-instr-generate -fcoverage-mapping
    --system-header-prefix= --no-system-header-prefix=kernel/)
endif()
