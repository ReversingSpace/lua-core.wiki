# File names

File names should be upper camel case, with the use of hyphens as a last resort (typically for clarity).  Periods (`.`) should not be used in the name prior to the suffix or the extension.

## Suffix

Files may contain an optional suffix prior to the extension if it is required.  Variants of this are listed below.

The suffix order is irrelevant (save for virtual machine specific markings); for parsers looking to track optimisations, look for the suffix array and work from there.  Since Lua is typically immune to platform issues, we need not worry about those; for the purposes of listing a minimum version, or platform, place it in the head of the file unless it is too complex, otherwise use the Virtual Machine specific code suffix as defined below.

### Optimised variants (`.opt`)

Optimised variants shall be marked with `.opt`, and shall never be marked as a debug copy.

Optimised variants shall be variants which are faster than their non-optimised variants; if a slower, better documented/clearer copy can be made, or a VM-specific optimisation variant can be made, the older versions may be renamed such that the new variants may be appropriately marked.

### Debug variants (`.dbg`)

Debug variants shall be marked with `.dbg`.  They are typically incompatible with other tags that require speed or trimmed down constructions, and as such other variants (such as `.opt`) may be incompatible with them.

### Test Scripts (`.test`)

Test scripts shall be marked with `.test`.  These are scripts rather than implementations, designed to perform tests on the given file.

Test scripts shall be associated with the file itself and treat the `source` file as root (thus if they include a file they should either use `.script`, or other relative pathing methods if they do not wish to use absolute inclusion).

### Virtual Machine specific code (`._<type>_`)

Virtual Machine specific code shall use a special suffix.  This suffix type shall always come last, and uses the special marking because it is typically reserved from optimised variants, or variants which run significantly faster (or differently) on a given platform or architecture.  This is generally a rarity, but due to LuaJIT, and older projects (like Lua-LLVM), it can occur.

At this time only the following types are known and of concern:

 - Lua (official) but NOT LuaJIT should be marked as `._official_`;
 - LuaJIT should be marked by version as `._luajit_<version>_` (e.g. `_luajit_2.1.0_` for LuaJIT 2.1.0);
 - Lua and LuaJIT need not be marked.

Do not mark suffix information beyond major and minor version; do not mark suffix information for beta releases (as they are typically subject to change).