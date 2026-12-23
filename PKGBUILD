# Maintainer: csmantle <aur at csmantle dot top>
# Contributor: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# shellcheck shell=bash disable=SC2034,SC2154,SC2164

pkgbase=linux-csmantle
pkgver=7.3.10.arch1
pkgrel=1
pkgdesc='Linux'
url='https://github.com/archlinux/linux'
arch=(loong64)
license=(GPL-2.0-only)
makedepends=(
  bc
  binutils
  cpio
  gettext
  glibc
  libelf
  libgcc
  openssl
  pahole
  perl
  python
  rust
  rust-bindgen
  rust-src
  tar
  xxhash
  xz
  zlib
  zstd

  # htmldocs
  graphviz
  imagemagick
  python-sphinx
  python-yaml
  texlive-latexextra
)
options=(
  !debug
  !strip
)
_srcname=linux-${pkgver%.*}
_srctag=v${pkgver%.*}-${pkgver##*.}
source=(
  https://cdn.kernel.org/pub/linux/kernel/v${pkgver%%.*}.x/${_srcname}.tar.{xz,sign}
  $url/releases/download/$_srctag/linux-$_srctag.patch.zst{,.sig}
  config.x86_64  # the main kernel config file
)
validpgpkeys=(
  ABAF11C65A2970B130ABE3C479BE3E4300411886  # Linus Torvalds
  647F28654894E3BD457199BE38DBBDC86092693E  # Greg Kroah-Hartman
  83BC8889351B5DEBBB68416EB8AC08600F108CDF  # Jan Alexander Steffens (heftig)
)
b2sums=('85a6e43a858680c26554ec38459a12e7d87baa6c0c2a8e91e3ea596ec0b5f763ef54812702cb25b5f46284c5060f5e3c927068c974d8fdf0c2ccac9b55033b68'
        'SKIP'
        'a3380946d2ac58f5c272a4599522505c74bdf5c0e5040bd485bf4d0affe111a5d31ff9dc19e35b7becda12e6b680e37b8d5f49b1642b358de8749c1c89b38aae'
        'SKIP'
        'b78186b71b17e0dd00a1f28c13b7dd6309ed68f8bcd595ff6495d00f7b1f39d1af91c7cd404f6df3f92886cacbcde44e83ab1b660c1e1e7c5fbf9c8bd212b56b'
        '652069e50060a3d84530f004f7064d98d6ac9bb02e690a3510d092d0df17598c9b3d564ae07fdb0dbbecc68d2d12d58c4c78c02cc08fbcbb8c01ba6e6256d922'
        '129b78bc127fd78c4401189a76462f5187b8a248b973860e3f8c3f94c63ad57c1f166c77e8b02065105d9e9dbea132abaf806470ba9f18c046fb60756699a434'
        '3cb1f87e5199c42dd63b51c900e09486beed7aede65866e7f2a29e0f8b3ef843e13253584c2b6c30fdec4b3e11ff30ca6c829a51b43729c695deaa729495aec1'
        'de55c0910534fd5e8cf450e0d6904c0bbfdff326943c98c7e6972aeb52a6a717b33ad34ad09839e5bd511cc1e5370114e97a71bb3bedeed114da798b7803a4cf'
        '98ecc58a9a331fd79d40f4a2f90dd0107b5db4afa63485f6fa339fd91223709c4ae27cf6a07f92cd6d111368c179b56de6f3dab5995619536df9b2156e9c113a'
        '361ef20d374fa6369c1721b6332d38646cbbd83a4d93f795bf9a29658a2488ce8074d52965625e3382863430eae321b6095462344b7dcc6acd670538e9409845'
        '362608c14691b1d36f72a2cf785a1ae532c6db9cff5e434f48299abbb37592c303845651402f622e3d516c85808e41ed2d3b2cf77365837dd4231d04aa101c49'
        '0cc5fbb8a68e9cb82b7747c649d73efa6c80c52c3b9084fa09751a96c2db6270ef0792ab0ad93f1412ec07f4b2ab739ef24ac60b73832bce304743eb72b4bde8'
        '137782d9d93ba4cfee0b5f4f2f16cd0c44ec548223617d528bd1dd6e4034aed6a7d722bc7020bfb6671585a37f8d607b5fd0876f78782bac004dda6a9c3047ed'
        '446ea0f5d29b75e6dc438229bc4d052b79bd4dd629e0a5d75c0ad92edbda1f5af6355820d987d1d0ab1e35d178c2491edf4146b9ed2c704426e733e44637803f'
        '19a1c28823b8984201263fd0d55a365cd8f9572884c7392733a745def7d1d249425787715ecd00d5ac3d8cd422891fa06a17dc113496b62a948b783495a7c11c'
        'e7912ec67ca5086bfbec305ddafa34c17a8b97a08104ba8540715d1c0177d9497a8ec8647aa4c5d743be558678fa91720035b152fed47fe3caa41e0586b77a55'
        '3384b3c5a2cf62e4c58a898d18e4a403e0671336467dc12d0772987188274063b9a6c40ca9fa21374df156fd1350c84140c51a8924623abfab8912a80fa63f0b'
        '06f359196349d4afbaa3f9053dad6e9b0bfeefa5371fcf14fb7baec79f17bd6658e8a82ca641daebcee95c0d769b7749395abf2ae783353db56ce9b3afb13e06'
        '248a080d5a03a05572511e74beded57ae271f9bccb8b83952adc728be3527d50077a6d3988ccb999927a34d082bb66c2fd9a851175018d536b00fcfda4854506'
        '7183d6dfe1ba189ed38283e9d5f0931e5332226b97d01d8523bd87ab8e100a84e1dbfccaa846ff301986276fb2f329c07c9e7616c2dc466c62672a189c5befb3'
        '4efc8a9d933b65586fec1c3d59e58fc61b07b8bd1a6374b8c1ecceecdeed5fd23f0d205c061cb502ae9d0304626fd9bb0a236033c4d48fe494e0f692c9b157ac'
        'db9ec20b73d8d07f3586708ee0deadb3e67f1d31d46b6487a0eda2bde580cd13a11e9f2c603f4a7f7ea53336bf3a662ba59008914a385d1ad3618211203dd058'
        '6cfe32a9244e5ac947361c5e5cb1d8cf62a894e5a60b3dadf86d8ac8b544689b6d221c50592873466fc36bdf9592c09b0d2c2622b8136d23aaebfe20a201b207'
        '488c5d3511c8d1bc193bf63477a42d56b7fef028532f5fa2c846601b723f9509d46a63aa3a3706a2629854e50aa250df0e92ef4c4b6b0eede6ee9218136f05a6'
        '76ec21a61ae22cdd921b6082e45288384209c99b1b3705a5c7eea4140d9e582c3c39e1877f77a99123423616cc8e0a4ff9a17129a1f3418214d54c76394808f7'
        '076460629374a72bf5a58bc41d21acde27c654b73d3b3b8049a26df14a9e6dc124c1b8491e333a9559a3ef26120fed671948bb5715e686743c3350ceb559f45a'
        '30640ad14b933e6960041329278b277816f2f0e30fadbcc114c7bd22fa51d97d804ff4902c4d4dc662411d95b5f1e23dd310847a677f246a5ccfa9c5dadcc374'
        '34cfeee40e22f164dce8e7d12447f688e4074cec73ccf2826d975d5cfe52eef53fdc16948e18c3a57a8316832c6ed8fedbe858490d6be0974536e0009d83334c'
        'f6d3fc54981d2b0f67f22f0ba11ea7ed0eef3a6df1321b482514c73ac64dd070e5b836df00ff7b296fb84aaba91305823c5831563f33060378bd8910400a8740'
        '79dc867a8a3db40dda61581619a8d00c6c44a6aa05b9b36c93e721f04760e6476ac7634c1b1097acee4ecd45552abba142dd82a6d959ef6dc21cf4b98e688dbe'
        '46a9d4f7daa6286ada0c8b63769c017e0c6954d84014da44460209d6a53a09548dfc691494425971c654b4240816518e84370101d2feb8450fd6777b485125f0'
        'e6f1ebec88c35d2ef3b647bc15371365e870014bcfaadc2bc5c4856c2176b5b461bad2d33c20a2c0852ee035f60138ce75a0b79487adc26a15064c9f404bf3f5'
        '8e8b7b028380841e2217c9ef98f4ab14a0af1efe8ae4373e1ffcc774e9ddc0430c2093fa7dd252952f5b16203687fc46de5f05c5ee07069e6e1704b63076b6c6'
        '575ece56ec49b66397faa97684f0ae89b6dc34102506bea352f983bf3e17d5ffaad05f8db8a7eff89e1440043b511305d1a720e55021501e9b38f4a1d55ab47f'
        'f0bb07905fead7a3544b18bb3a6ccd1d1949469e3cad5d10358991215a06dea96fc209ca8b1293461d1f21863709ffda17f940562d078e8460d47c445d883072'
        '1572d197614a65f67b92fe064510222e4b550472776a7ed8145a0b561be26eb9363a1917deddf99170e7fbe00b0ee254bf0a4e25f2d0b16d49ef6cfdf81f0859'
        'bbe2f9f3b5cd587955571747c173e50f51ca9a43c0646db969329ee7c81529cf87bef75a494fa9d0a9247cfaac7c37c65eb0894127efd7923d78a54a089b62a1'
        'ab2889333e3e5521d1e6499a1d5c88382bb3313d6d148fb62fbfd1ba9eb1d9fc65350c92942308bed4e9efe52c51807c61a7f324847c4d013dda4f49b0215bbf'
        '797d7523a3873285552b1f8393bc61ccc3dc99b43efbfbab74a326148456f9c28dfd2a2c475470dbd22c7356fe890c5dc1bb604791930f06cc77d2f04e5a00d4'
        'f06c403a7bb17bbc6e9ad6c9e2a4bfad83ea0a55553e5cddab9cfa02cf469baedfe480a4d6284547c70ab98707aa7ddac831a370c61b62b10058d72230016691'
        'c71e8cb18208d3f611cb87ee18371f53371ba31914723d306c9bd1e2d48c920cfa513020d6d568eddb6e5fa14deda5a8e1df5966bd892f98e22af4e33ae5fdea'
        'b81f3f2654fff2e0bdc0cd685bb211ab6fa3f80db6485631451f883572f1dbb29109acbf9a82a6f36a6f90e2f0d1dce762cd05fc19af1dbd4d3db38d3dc2f68b'
        '30734176900bd6d4e7a2df3bfbb9fa19aef2421e4b2e21527aca412f625b2430de9b4256eb5c25ba0dae3d08d16460b5ce080223a3c3090c2c3c4e9c5387f857'
        '691cdad72cac967deeeedde76a7788012dea3bb77c0ac4f242c114fb0575f109be99dc32dddb0712d428f20b1a062a387a8d5287057740afbfdb1b68a470a1bc'
        'bc0c9afaa909e8e701c85161c6d50dc16ee4852f2097404d802e531012b5438d44425229b4cc8c0090065ff471afcda91de9ed021e982730a1711ca82709c17d'
        '396a5e118164fe33f38c5132d99c163da03650573423aeeee5c5d0134c6b64cc19fc56058f7e0b74a3a3b8e5a2a3083ac826bc9bd976773b7e6d43f5a1fdb384'
        'dd07bf1cb5e1b04464559aef4361428cb948193fb4f1553e3ff1d026816c54f386c3423d348cf82c146ba1145143cdb33a67b367d65021bb756743e03cb3b0c3'
        '9abcd4bdf4ccc0d3af0bf714dd30c8acf2c2a404785f9214f58dc0f1a5bba33b6849a83c5a954598708dd7d905247464dd313a4e8b46ec1e3fb05e90ee076a84'
        '974f061c6677a97230d9c3345f5026949b2d28e6bdfa0fed1983ed2dcc3bfdb92c0e64cb5d806debae4856c88ad80e13e46c67f2324d502f08be23e32ce4fde9'
        '1aa973d0dd2b152edf1d2dcb24354aa12723c4f2807e598d80d804b7103956d61d77c351475fd6b40d567d35878f05b2a1ce817b4e99be6e7c427dfb9429ab01'
        'a1917764947a577a726d4f02d1cbe23ace1c7d89a01a6c6e316b7cda03beae983fd1082142c539eef41a304b7bc44903dede2b6a604e01d0f2cbc48a48d3aa54'
        'df767a14c83f72b35d5c4553c2edde0271591605da7a6bfe32af6317d89509a1e3cfeff54a0085816a4cf0f0771600515c446b0cc310dd22ea277e5df3f708e9'
        '24d9e44ff8afc55bf114effa65fd766f7fdb2a92d411681e25202fdb05e7f43b2f6469900d7812045069bad95758ad41f566268e1acc8ea389787d6a6fc4ebd6'
        '83c0592102b3f6ad0000484eef3109386ac5ae9e7ad74e2b235b34fe3571cdb0c5cc580848808816b6b1334bcaaa26d04ff6ac8b42c1a60b04eae78ffde17b49'
        '06664cdd5f8cffb336c12d50ca714836ef9cc5997d192d2a15864eb1b77cb7fc84eca674ab417f07a43bb4506b5a0bd91cfdae9348ee982f5389d37f7dbf5a15'
        'f4234370dc969baa62478e5b542fcb8487ed925e63dcc5e0883d7ef8867f9e1cfe31fdf275b9597709d804468021c528d149faa5a0f0f1cd1299dc7aae3742a0'
        'c2d1531d33ccc1067aa48feb71c1a85ea215fb13af4bbd15c6f0226143bfe34a63fd02f54e5041e82b42f387d3d5f5ce1001acfba40b67b68ae6858c1bbe6070'
        '6ce9b8e88a5538edf43d8b9ac5d0282a151de72cbd01c04671e641f48296cd57ac222358847a8f096e803bbd348bf4421aa926948efb59e694dc74e20d82b8f1'
        'fe5ab2c46731581dae8aa7267d20c1fd08d27e2bcb6551b3424fc7d14ee6e6e81c57e3226998945175ad02c77a318b842df95c6568f7b7648e181584ea4d9f40'
        '8c0564998c4621896be1a6f891ca96261015256892cfc59017ae53d20f90d41c14abcc0d104d1972d400a4d28b03f393873a9c1070546b983fc93c74b0785777'
        '3153812932499a39e60aa3c28b5d090fce61d50b3dca6c09a8ae54eb7d5209b70d1ea370863772610220aab803a0004111508d28b2164367266a6f9c14805c39'
        '6ad5d37a99e35637238034fa5258f032e74d11e8826453a5452a9fffa53e24e121593b31337f0081dba40019d2d6e8cd192dc23b532890f566ad9bfee88b3623'
        '91ee11d8cbbf04cc3302c6c54d08abc19d8caad987b088e8f8d6acf2cd3739ed3d2aeea896567956da1d962b2a909dc4029011fb0c957e7000d3119280edbe0d'
        '365c848bdc77c5bb4a9af525ab227af45a565ee357fb4f485636aafffdbc00f58ea194062bac48735d3de21cb3d8e412e8bddd8fff89099aaeeac94b5ed292f9'
        '7020e8b606fcdff5d30c7ebb6db400cc005daff258180d3f5a56a8fc56bc8f6b7351d8b8350c5eaf76ee9064ff0514802569f385a1b1e36eb3d6377265a46525'
        '4f6b29f095c2ddcc6a913ff4c6575cab9e59ec77a4790f429ee6ae7f5b4281841ac8c626c2f3000e1ae49fe98e4bb07ea05152e1b124e070bf927a27dc1777da'
        'ab8102af1507aebb8946c248d14d9d1952c6a6788def9bf9d117bda49ed76bde45d3d21b0e3079d31f0641a3a4301668c0eac1eeb576967d8121dd6ecb675b4d'
        '6ae53669b258efa36848cbd99ce726fcc9bb7b21ff83a2dc2be5128774afb39c6a32f9be331fe3cd8b64379ac506850671f7c12f7379e354a233e1d1ed56519c'
        'f8f4e45308fddeb4e6122558e5562459f6eb053ab3352beffb7ca82872aceecc4441263b9d3b04e6e6939580ba27e31efbf8b3679093f0976dbe19252549a5ef'
        'ecad73a137f115e37ef5cf2f0290068b501ebfec38468d497ca62343a9ced3887f4f056a29fdccb2a13f3e13f6e2ffab47d431dba22e20dc2607ee8296cd6c18'
        'fc756431df122903a6af4e1578815d86f2b168f3c7490de74933d2d8759fb24e6c13fec4e280e0d160a01fb7e10ad8409b796634b4eeb56dc6a86e11a89f5f9e'
        '0d342abf5fbdf87c0779aa0455780d2f90dfe5fb7dde54ad849a51d76a1cd46cbfc4e4f2f7796d2f4f5bdef1c25197b36da6d06578a1d5ccd5bde54c6c5ef6ba')

export KBUILD_BUILD_HOST=archlinux
export KBUILD_BUILD_USER=$pkgbase
export KBUILD_BUILD_TIMESTAMP="$(date -Ru${SOURCE_DATE_EPOCH:+d @$SOURCE_DATE_EPOCH})"

prepare() {
  cd $_srcname

  echo "Setting version..."
  echo "-$pkgrel" > localversion.10-pkgrel
  echo "${pkgbase#linux}" > localversion.20-pkgname

  local src
  for src in "${source[@]}"; do
    src="${src%%::*}"
    src="${src##*/}"
    src="${src%.zst}"
    [[ $src = *.patch ]] || continue
    echo "Applying patch $src..."
    patch -Np1 < "../$src"
  done

  # Ensure amdkfd is avaliable
  sed -i '/^[[:space:]]*depends on DRM_AMDGPU && (/ {
    /LOONGARCH/! {
        s/)[[:space:]]*$/ || LOONGARCH)/
    }
  }' drivers/gpu/drm/amd/amdkfd/Kconfig

  echo "Setting config..."
  if [ $CARCH == loong64 ]; then
    ./scripts/kconfig/merge_config.sh \
      "$srcdir"/config.x86_64 \
      "$srcdir"/001-arch4loong64-addition.frag.config \
      "$srcdir"/002-aosc-loongarch64-16k.frag.config \
      "$srcdir"/003-local.frag.config
  else
    cp ../config.x86_64 .config
  fi
  make olddefconfig
  #make listnewconfig
  #make menuconfig
  make prepare

  make -s kernelrelease > version
  echo "Prepared $pkgbase version $(<version)"
}

build() {
  cd $_srcname

  make htmldocs SPHINXOPTS=-QT &
  local pid_docs=$!

  make all
  make -C tools/bpf/bpftool vmlinux.h feature-clang-bpf-co-re=1
  wait $pid_docs
}

_package() {
  pkgdesc="The $pkgdesc kernel and modules"
  depends=(
    coreutils
    initramfs
    kmod
  )
  optdepends=(
    "$pkgbase-headers: headers and scripts for building modules"
    'linux-firmware: firmware images needed for some devices'
    'scx-scheds: to use sched-ext schedulers'
    'wireless-regdb: to set the correct wireless channels of your country'
  )
  provides=(
    KSMBD-MODULE
    NTSYNC-MODULE
    VIRTUALBOX-GUEST-MODULES
    WIREGUARD-MODULE
  )
  replaces=(
    virtualbox-guest-modules-arch
    wireguard-arch
  )

  cd $_srcname
  local modulesdir="$pkgdir/usr/lib/modules/$(<version)"

  echo "Installing boot image..."
  # systemd expects to find the kernel here to allow hibernation
  # https://github.com/systemd/systemd/commit/edda44605f06a41fb86b7ab8128dcf99161d2344
  install -Dm644 "$(make -s image_name)" "$modulesdir/vmlinuz"

  # Used by mkinitcpio to name the kernel
  echo "$pkgbase" | install -Dm644 /dev/stdin "$modulesdir/pkgbase"

  echo "Installing modules..."
  ZSTD_CLEVEL=19 make INSTALL_MOD_PATH="$pkgdir/usr" INSTALL_MOD_STRIP=1 \
    DEPMOD=/doesnt/exist modules_install  # Suppress depmod

  # remove build link
  rm "$modulesdir"/build
}

_package-headers() {
  pkgdesc="Headers and scripts for building modules for the $pkgdesc kernel"
  depends=(
    binutils
    glibc
    libelf
    libgcc
    openssl
    pahole
    xxhash
    zlib
    zstd
  )
  provides=(LINUX-HEADERS)

  cd $_srcname
  local builddir="$pkgdir/usr/lib/modules/$(<version)/build"

  echo "Installing build files..."
  install -Dt "$builddir" -m644 .config Makefile Module.symvers System.map \
    localversion.* version vmlinux tools/bpf/bpftool/vmlinux.h
  install -Dt "$builddir/kernel" -m644 kernel/Makefile
  if [ $CARCH == x86_64 ]; then
    install -Dt "$builddir/arch/x86" -m644 arch/x86/Makefile
  elif [ $CARCH == loong64 ]; then
    install -Dt "$builddir/arch/loongarch" -m644 arch/loongarch/Makefile
  fi
  cp -t "$builddir" -a scripts
  ln -srt "$builddir" "$builddir/scripts/gdb/vmlinux-gdb.py"

  if [[ $(scripts/config -s CONFIG_HAVE_STACK_VALIDATION) = y ]]; then
    install -Dt "$builddir/tools/objtool" tools/objtool/objtool
  fi

  if [[ $(scripts/config -s CONFIG_DEBUG_INFO_BTF_MODULES) = y ]]; then
    install -Dt "$builddir/tools/bpf/resolve_btfids" tools/bpf/resolve_btfids/resolve_btfids
  fi

  echo "Installing headers..."
  cp -t "$builddir" -a include
  if [ $CARCH == x86_64 ]; then
    cp -t "$builddir/arch/x86" -a arch/x86/include
    install -Dt "$builddir/arch/x86/kernel" -m644 arch/x86/kernel/asm-offsets.s
  elif [ $CARCH == loong64 ]; then
    cp -t "$builddir/arch/loongarch" -a arch/loongarch/include
    install -Dt "$builddir/arch/loongarch/kernel" -m644 arch/loongarch/kernel/asm-offsets.s
  fi

  install -Dt "$builddir/drivers/md" -m644 drivers/md/*.h
  install -Dt "$builddir/net/mac80211" -m644 net/mac80211/*.h

  # https://bugs.archlinux.org/task/13146
  install -Dt "$builddir/drivers/media/i2c" -m644 drivers/media/i2c/msp3400-driver.h

  # https://bugs.archlinux.org/task/20402
  install -Dt "$builddir/drivers/media/usb/dvb-usb" -m644 drivers/media/usb/dvb-usb/*.h
  install -Dt "$builddir/drivers/media/dvb-frontends" -m644 drivers/media/dvb-frontends/*.h
  install -Dt "$builddir/drivers/media/tuners" -m644 drivers/media/tuners/*.h

  # https://bugs.archlinux.org/task/71392
  install -Dt "$builddir/drivers/iio/common/hid-sensors" -m644 drivers/iio/common/hid-sensors/*.h

  echo "Installing KConfig files..."
  find . -name 'Kconfig*' -exec install -Dm644 {} "$builddir/{}" \;

  if [[ $(scripts/config -s CONFIG_RUST) = y ]]; then
    echo "Installing Rust files..."
    install -Dt "$builddir/rust" -m644 rust/*.rmeta
    install -Dt "$builddir/rust" rust/*.so
  fi

  echo "Installing unstripped VDSO..."
  make INSTALL_MOD_PATH="$pkgdir/usr" vdso_install \
    link=  # Suppress build-id symlinks

  echo "Removing unneeded architectures..."
  local arch
  for arch in "$builddir"/arch/*/; do
    if [ $CARCH == x86_64 ]; then
      [[ $arch = */x86/ ]] && continue
    elif [ $CARCH == loong64 ]; then
      [[ $arch = */loongarch/ ]] && continue
    fi
    echo "Removing $(basename "$arch")"
    rm -r "$arch"
  done

  echo "Removing documentation..."
  rm -r "$builddir/Documentation"

  echo "Removing broken symlinks..."
  find -L "$builddir" -type l -printf 'Removing %P\n' -delete

  echo "Removing loose objects..."
  find "$builddir" -type f -name '*.o' -printf 'Removing %P\n' -delete

  echo "Stripping build tools..."
  local file
  while read -rd '' file; do
    case "$(file -Sib "$file")" in
      application/x-sharedlib\;*)      # Libraries (.so)
        strip -v $STRIP_SHARED "$file" ;;
      application/x-archive\;*)        # Libraries (.a)
        strip -v $STRIP_STATIC "$file" ;;
      application/x-executable\;*)     # Binaries
        strip -v $STRIP_BINARIES "$file" ;;
      application/x-pie-executable\;*) # Relocatable binaries
        strip -v $STRIP_SHARED "$file" ;;
    esac
  done < <(find "$builddir" -type f -perm -u+x ! -name vmlinux -print0)

  echo "Stripping vmlinux..."
  strip -v $STRIP_STATIC "$builddir/vmlinux"

  echo "Adding symlink..."
  mkdir -p "$pkgdir/usr/src"
  ln -sr "$builddir" "$pkgdir/usr/src/$pkgbase"
}

_package-docs() {
  pkgdesc="Documentation for the $pkgdesc kernel"

  cd $_srcname
  local builddir="$pkgdir/usr/lib/modules/$(<version)/build"

  echo "Installing documentation..."
  local src dst
  while read -rd '' src; do
    dst="${src#Documentation/}"
    dst="$builddir/Documentation/${dst#output/}"
    install -Dm644 "$src" "$dst"
  done < <(
    find Documentation \( -name '.*' -o -name __pycache__ \) -prune \
      -o \! -type d -print0
  )

  echo "Adding symlink..."
  mkdir -p "$pkgdir/usr/share/doc"
  ln -sr "$builddir/Documentation" "$pkgdir/usr/share/doc/$pkgbase"
}

pkgname=(
  "$pkgbase"
  "$pkgbase-headers"
  "$pkgbase-docs"
)
for _p in "${pkgname[@]}"; do
  eval "package_$_p() {
    $(declare -f "_package${_p#$pkgbase}")
    _package${_p#$pkgbase}
  }"
done

source+=('001-arch4loong64-addition.frag.config'
         '002-aosc-loongarch64-16k.frag.config'
         '003-local.frag.config'
         '0001-FROMLIST-scsi-lpfc-Switch-memcpy_fromio-to-__read32_.patch'
         '0002-BACKPORT-FROMLIST-drm-Makefile-Move-tiny-drivers-bef.patch'
         '0003-FROMLIST-drm-radeon-Call-mmiowb-at-the-end-of-radeon.patch'
         '0004-FROMLIST-LoongArch-Update-the-flush-cache-policy.patch'
         '0005-BACKPORT-FROMLIST-PCI-ASPM-Allow-OS-to-configure-ASP.patch'
         '0006-BACKPORT-FROMLIST-PCI-vmd-Let-OS-control-ASPM-for-de.patch'
         '0007-BACKPORT-FROMLIST-drm-ttm-save-the-device-s-DMA-cohe.patch'
         '0008-FROMLIST-drm-ttm-downgrade-cached-to-write_combined-.patch'
         '0009-BACKPORT-FROMLIST-ACPI-PCI-check-if-the-root-io-spac.patch'
         '0010-FROMLIST-USB-core-Enable-root_hub-s-remote-wakeup-fo.patch'
         '0011-BACKPORT-FROMLIST-scsi-Bypass-certain-SCSI-commands-.patch'
         '0012-FROMLIST-PCI-Prevent-LS7A-Bus-Master-clearing-on-kex.patch'
         '0013-FROMLIST-drm-amdkfd-disable-HSA_AMD_SVM-on-LoongArch.patch'
         '0014-BACKPORT-FROMLIST-rust-export-BINDGEN_TARGET-from-a-.patch'
         '0015-FROMLIST-rust-generate-a-fatal-error-if-BINDGEN_TARG.patch'
         '0016-FROMLIST-rust-add-a-Kconfig-function-to-test-for-sup.patch'
         '0017-FROMLIST-kbuild-install-extmod-build-do-not-exclude-.patch'
         '0018-FROMLIST-PCI-Add-per-device-flag-to-disable-native-P.patch'
         '0019-BACKPORT-FROMLIST-LoongArch-detect-and-disable-sc.q-.patch'
         '0020-FROMLIST-pci-loongson-Avoid-L0s-on-LS7A1000-PCIe-x8-.patch'
         '0021-FROMLIST-gpio-loongson-64bit-Add-back-the-support-fo.patch'
         '0022-FROMLIST-dt-bindings-i2c-ls2x-i2c-Add-clocks-and-clo.patch'
         '0023-FROMLIST-i2c-ls2x-Add-clocks-property-parsing-and-ad.patch'
         '0024-FROMLIST-net-phy-motorcomm-Split-yt8521_config_init-.patch'
         '0025-FROMLIST-net-phy-motorcomm-Add-a-dedicated-.config_i.patch'
         '0026-FROMLIST-net-phy-motorcomm-Enable-analog-frontend-on.patch'
         '0027-FROMLIST-MAINTAINERS-Add-maintainer-entry-of-bitland.patch'
         '0028-FROMLIST-LoongArch-efi-Provide-sysfb_primary_display.patch'
         '0029-FROMLIST-LoongArch-PCI-Refresh-screen_info-after-res.patch'
         '0030-FROMLIST-LoongArch-PCI-Remove-vga-default-device-ove.patch'
         '0031-FROMLIST-LoongArch-video-Implement-primary-framebuff.patch'
         '0032-FROMLIST-efi-libstub-Enable-direct-sysfb_primary_dis.patch'
         '0033-FROMLIST-PCI-VGA-Enable-firmware-default-device-dete.patch'
         '0034-BACKPORT-FROMLIST-phy-core-Add-common-helper-for-get.patch'
         '0035-BACKPORT-FROMLIST-net-macb-limit-jumbo-frames-to-the.patch'
         '0036-FROMLIST-net-stmmac-dwmac-motorcomm-remove-the-devic.patch'
         '0037-FROMLIST-net-stmmac-dwmac-motorcomm-support-Wake-on-.patch'
         '0038-LOONGSON-LoongArch-Add-CPU-HWMon-platform-driver.patch'
         '0039-LOONGSON-drivers-firmware-Move-sysfb_init-from-devic.patch'
         '0040-LOONGSON-drm-radeon-Workaround-radeon-driver-bug-for.patch'
         '0041-LOONGSON-PCI-Limit-islolated-function-probing-on-bus.patch'
         '0042-AOSCOS-la_ow_syscall-add-kconfig-for-module.patch'
         '0043-AOSCOS-drm-ttm-downgrade-cached-mappings-for-non-coh.patch'
         '0044-AOSCOS-loongarch-basic-boot-support-for-legacy-firmw.patch'
         '0045-AOSCOS-loongarch-parse-BPI-data-and-add-memory-mappi.patch'
         '0046-AOSCOS-loongarch-add-MADT-ACPI-table-conversion.patch'
         '0047-AOSCOS-loongarch-correct-missing-offset-of-PCI-root-.patch'
         '0048-AOSCOS-loongarch-fix-missing-dependency-info-in-DSDT.patch'
         '0049-AOSCOS-loongarch-fix-DMA-address-offset.patch'
         '0050-AOSCOS-loongarch-fix-HT_RX_INT_TRANS-register.patch'
         '0051-AOSCOS-arch-loongarch-add-la_ow_syscall-as-in-tree-m.patch'
         '0052-AOSCOS-drm-amdgpu-radeon-disable-cache-flush-workaro.patch'
         '0053-AOSCOS-Revert-rcu-Fix-rcu_barrier-VS-post-CPUHP_TEAR.patch'
         '0054-AOSCOS-drm-amdgpu-disable-ABM-Adaptive-Backlight-Man.patch'
         '0055-AOSCOS-kvm-disable-enable_virt_at_load-by-default.patch'
         '0056-AOSCOS-drm-radeon-limit-mmiowb-hack-for-radeon_ring_.patch'
         '0057-AOSCOS-USB-core-only-enable-root_hub-wakeup-on-MACH_.patch'
         '0058-AOSCOS-ACPI-scan-Add-pwm_lookup_entry-for-PWM3-on-LS.patch'
         '0059-AOSCOS-loongarch-re-introduce-add_numamem_region-ini.patch'
         '0060-AOSCOS-drm-amdgpu-disable-Panel-Self-Refresh-v1-and-.patch'
         '0061-AOSCOS-drm-ttm-fix-incorrect-caching-type-caused-by-.patch'
         '0062-AOSCOS-init-allow-disabling-DEBUG_KERNEL-when-EXPERT.patch'
         '0063-AOSCOS-PCI-Use-local_pci_probe-when-the-elected-CPU-.patch'
         '0064-BORE-linux7.3.10-bore-7.0.6.patch'
         '0065-CSMANTLE-LoongArch-Add-CONFIG_LOONGARCH_NATIVE_CPU.patch'
)

# vim:set ts=8 sts=2 sw=2 et:
