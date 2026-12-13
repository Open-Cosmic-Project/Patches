# Parche local a smithay-renderer-vulkan 0.1.2

Copia de https://crates.io/crates/smithay-renderer-vulkan 0.1.2 (MIT OR Apache-2.0).

Único cambio (src/device.rs, `filtered_instance_exts`):
`Vec<*const i8>` -> `Vec<*const std::ffi::c_char>`

Motivo: en aarch64 `c_char` es `u8`, no `i8`; con `*const i8` fijo el crate no
compila en aarch64-unknown-linux-gnu (E0277/E0308). Pendiente reportarlo upstream
y quitar esta copia cuando exista una versión corregida.
