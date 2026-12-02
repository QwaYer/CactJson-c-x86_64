# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright (C) 2026 CactOS Project

# ==============================================================================
# CactJson-c-x86_64 — json-c for CactOS userspace
# ==============================================================================
#
# json-c is CMake-only upstream; this is a CactOS build of the same sources
# (the Cact addition), against CactLibc, with generated json.h and pinned
# config.h/json_config.h (see PORTING-x86_64.md).
#
#   build-meson/libjson-c.so   shared, fixed base 0x37000000 (libjson-c.ld)
#
#   meson setup build-meson --cross-file cross/x86_64-cact-clang.ini
#   ninja -C build-meson            # libjson-c.so
#   ninja -C build-meson stage      # .so + headers into LocalRepo
#   ninja -C build-meson pkg        # repo/json-c-<ver>.cpkg
# ==============================================================================

project('cact-json-c', 'c',
  version: '0.18',
  meson_version: '>=1.0.0',
  default_options: ['c_std=gnu99', 'warning_level=0', 'buildtype=plain'])

fs = import('fs')
bash = find_program('bash')
ld = find_program('ld')
python3 = find_program('python3')
src_root = meson.project_source_root()

_cactlib = get_option('cactlib')
cactlib = _cactlib.startswith('/') ? _cactlib : src_root / _cactlib
_lr_lib = get_option('lr_lib')
lr_lib = _lr_lib.startswith('/') ? _lr_lib : src_root / _lr_lib
_cpkg_py = get_option('cpkg_py')
cpkg_py = _cpkg_py.startswith('/') ? _cpkg_py : src_root / _cpkg_py
cactlib_inc = cactlib / 'include'
if not fs.is_dir(cactlib_inc)
  error('CactLibc headers not found at ' + cactlib_inc)
endif

json_c_args = [
  '-ffreestanding', '-fno-stack-protector', '-nostdlib', '-nostdlibinc',
  '-D__CACT__', '-w',
  '-isystem', cactlib_inc,
]

# Upstream's json.h is generated from json.h.cmakein; the only placeholders are
# the two optional sub-headers (both enabled here).
json_h_cfg = configuration_data()
json_h_cfg.set('JSON_H_JSON_PATCH', '#include "json_patch.h"')
json_h_cfg.set('JSON_H_JSON_POINTER', '#include "json_pointer.h"')
json_h = configure_file(input: 'json.h.cmakein', output: 'json.h',
                        configuration: json_h_cfg)

libjson_c_a = static_library('json-c',
  files(
    'arraylist.c', 'debug.c', 'json_c_version.c', 'json_object.c',
    'json_object_iterator.c', 'json_tokener.c', 'json_util.c', 'json_visit.c',
    'linkhash.c', 'printbuf.c', 'random_seed.c', 'strerror_override.c',
    'json_pointer.c', 'json_patch.c',
  ) + [json_h],
  c_args: json_c_args,
  include_directories: include_directories('.'),
  pic: true)

libjson_c_so = custom_target('libjson-c-so',
  input: libjson_c_a,
  output: 'libjson-c.so',
  command: [ld, '-m', 'elf_x86_64', '-shared', '-nostdlib',
            '--hash-style=both', '-soname=libjson-c.so',
            '-T', src_root / 'libjson-c.ld', '-o', '@OUTPUT@',
            '--whole-archive', libjson_c_a, '--no-whole-archive'],
  depend_files: files('libjson-c.ld'),
  build_by_default: true)

# ------------------------------------------------------------------------------
# Stage into the image tree and build the package
# ------------------------------------------------------------------------------
include_dir = lr_lib / 'include' / 'json-c'
public_headers = files(
  'arraylist.h', 'debug.h', 'json_c_version.h', 'json_inttypes.h',
  'json_object.h', 'json_object_iterator.h', 'json_tokener.h', 'json_types.h',
  'json_util.h', 'json_visit.h', 'linkhash.h', 'printbuf.h',
  'json_pointer.h', 'json_patch.h',
)

port_py = python3.full_path()
port_bash = bash.full_path()
port_ld_so = libjson_c_so

run_target('stage',
  command: [bash, '-c',
            'set -e; D="$1"; I="$2"; SO="$3"; JH="$4"; JCFG="$5"; shift 5; ' +
            'mkdir -p "$D" "$I"; ' +
            'cp -fL "$SO" "$D/libjson-c.so"; ' +
            'cp -f "$JH" "$I/json.h"; cp -f "$JCFG" "$I/json_config.h"; ' +
            'for h in "$@"; do cp -f "$h" "$I/"; done',
            'bash', lr_lib, include_dir, libjson_c_so, json_h,
            src_root / 'json_config.h'] + public_headers)

pkg_src = src_root / 'pkg' / 'json-c'
pkg_repo = src_root / 'repo'

run_target('pkg',
  command: [bash, '-c',
            'set -e; PD="$1"; PY="$2"; CPKG="$3"; REPO="$4"; SO="$5"; JH="$6"; JCFG="$7"; shift 7; ' +
            'mkdir -p "$REPO"; rm -f "$REPO"/*.cpkg; rm -rf "$PD/payload"; ' +
            'mkdir -p "$PD/payload/lib" "$PD/payload/include/json-c"; ' +
            'cp -fL "$SO" "$PD/payload/lib/libjson-c.so"; ' +
            'cp -f "$JH" "$PD/payload/include/json-c/json.h"; ' +
            'cp -f "$JCFG" "$PD/payload/include/json-c/json_config.h"; ' +
            'for h in "$@"; do cp -f "$h" "$PD/payload/include/json-c/"; done; ' +
            '"$PY" "$CPKG" build "$PD" --repo "$REPO"; "$PY" "$CPKG" index "$REPO"',
            'bash', pkg_src, port_py, cpkg_py, pkg_repo, libjson_c_so, json_h,
            src_root / 'json_config.h'] + public_headers)
