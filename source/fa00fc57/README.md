# Build nockchain-api fa00fc57

The [source patch](changes.patch) applies to [Nockchain f31113db](https://github.com/nockchain/nockchain/tree/f31113db37efc565e3bb53484def8c09befdd847). It changes block delivery, transaction processing, proof verification, noun traversal and hashing and snapshot handling. The application source is available under the upstream [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE) terms. See the [Rust dependency notices](rust-notices.txt) and [native component notices](native-notices.txt).

## Reconstruct the application

Start in this directory of the distribution repository. Use Git, rustup and the Rust toolchain pinned in the application checkout. On Ubuntu 24.04 x86-64 install build-essential, clang, cmake, libclang-dev, libssl-dev, llvm-dev, pkg-config and protobuf-compiler.

```sh
set -eu
supplement=$PWD
sha256sum -c SHA256SUMS
git clone https://github.com/nockchain/nockchain.git app
cd app
git checkout --detach f31113db37efc565e3bb53484def8c09befdd847
git apply --index "$supplement/changes.patch"
test "$(git write-tree)" = 42cdd5d106eead8638427f3463a85e5ff9e9c6c4
```

## Build on Linux

Run from the reconstructed application root. Use a clean target directory. The release uses the default features, without an external kernel override.

```sh
unset KERNEL_JAM_PATH HONK_HOONC_OCTS_TYPE_138_JAM_OVERRIDE
target=x86_64-unknown-linux-gnu
cargo fetch --locked --target "$target"
cargo build --locked --release --offline -p honk --bin honk --target "$target"
mkdir -p assets target/honk-store
"target/$target/release/honk" --cache-dir target/honk-store --output assets/dumb.jam \
  --prelude hoon/common/hoon.hoon hoon/apps/dumbnet/outer.hoon hoon
cargo build --locked --release --offline -p nockchain-api --bin nockchain-api --target "$target"
sha256sum assets/dumb.jam "target/$target/release/nockchain-api"
```

Published kernel: `6a0ae2185c230c13b0e9d20b6a4eb2a419de7f40a41ef1e81aa4e7851d5369ac`. Published Linux executable: `4f77d637585c465661b214d677814ad95e15a7a3d8006ef0f688eb3bdc7962a2`. The tree check verifies source identity. Compiler paths, system libraries and build settings can affect the executable digest.

## Modify or relink the libraries

This executable uses EquiX 0.2.5 and HashX 0.3.4 under the [GNU LGPL version 3](lgpl-3.0.txt), incorporating the [GNU GPL version 3](gpl-3.0.txt). You may modify the libraries, relink the application and reverse engineer it to debug those modifications. The [source archives](crates/) also include dynasmrt 3.2.1 and option-ext 0.2.0 under the [Mozilla Public License 2.0](MPL-2.0.txt). The four unmodified crates match the checksums in Cargo.lock.

To use local library sources, start in the same application root. Extract the archives, make your edits in the resulting directories and run the following Cargo commands. Keep the library names and compatible versions. This step deliberately allows Cargo to update the lockfile for path dependencies. For changes affecting the kernel build, repeat the Honk step with the same local overrides.

```sh
mkdir -p local-libs
for crate in "$supplement"/crates/*.crate; do tar xzf "$crate" -C local-libs; done
# Edit the extracted sources before building.
cargo build --release -p nockchain-api --bin nockchain-api --target x86_64-unknown-linux-gnu \
  --config 'patch.crates-io.equix.path="local-libs/equix-0.2.5"' \
  --config 'patch.crates-io.hashx.path="local-libs/hashx-0.3.4"' \
  --config 'patch.crates-io.dynasmrt.path="local-libs/dynasmrt-3.2.1"' \
  --config 'patch.crates-io.option-ext.path="local-libs/option-ext-0.2.0"'
```
