# Maintainer: Jorge Bomfim <jorgebomfim@gmail.com>
pkgname=cutefish-desktop-git
pkgver=2026.12.r549.bcbb039
pkgrel=1
pkgdesc="Cutefish Desktop Environment (C++/Skia Wayland compositor and native apps)"
arch=('x86_64')
url="https://github.com/cutefishos"
license=('BSD-3-Clause')

depends=(
  'wayland' 'mesa' 'libglvnd' 'libxkbcommon' 'libinput' 'seatd' 'systemd-libs' 'pam'
  'fontconfig' 'freetype2' 'harfbuzz' 'icu' 'expat' 'libpng' 'libjpeg-turbo' 'zlib'
  'libwebp' 'libtiff' 'libheif' 'libjxl' 'lcms2' 'openjpeg2' 'highway' 'abseil-cpp'
  'pipewire' 'wireplumber' 'ffmpeg' 'libva' 'libxcb' 'libarchive' 'fuse3'
  'libmtp' 'smbclient' 'libssh' 'libzip' 'libxcrypt' 'libxcursor' 'pcre2' 'qt6-base'
  'qt6-declarative' 'librsvg' 'mpv' 'curl' 'accountsservice' 'polkit'
  'gsettings-desktop-schemas' 'xdg-user-dirs' 'networkmanager' 'bluez' 'upower'
  'power-profiles-daemon' 'udisks2' 'gnome-keyring' 'xdg-desktop-portal'
  'xorg-xwayland' 'adwaita-icon-theme' 'gtk-update-icon-cache'
  'inter-font' 'noto-fonts' 'noto-fonts-cjk' 'noto-fonts-emoji' 'ttf-jetbrains-mono'
)

makedepends=(
  'git' 'cmake' 'ninja' 'pkgconf' 'clang' 'python' 'gettext' 'qt6-tools'
  'vulkan-headers' 'rust' 'cargo'
)

optdepends=(
  'sddm: Recommended display manager if not using cutefish-dm'
)

provides=('cutefish-desktop')
conflicts=('cutefish-desktop')
options=('!lto')

_repos=(
  cutefish-toolkit
  cutefish-framework
  qt-plugins
  icons
  cutefish-core
  filemanager
  terminal
  xdg-desktop-portal-cutefish
  settings
  system-monitor
  text-editor
  video-player
  calculator
  preview
  calendar
  cutefish-compositor
  wallpapers
  cutefish-dm
  cutefish-computer-use
)

source=(
  "libical::git+https://github.com/libical/libical.git#tag=v3.0.18"
)

for _r in "${_repos[@]}"; do
  source+=("${_r}::git+https://github.com/cutefishos/${_r}.git")
done

sha256sums=('SKIP')
for _r in "${_repos[@]}"; do
  sha256sums+=('SKIP')
done

pkgver() {
  cd "${srcdir}/cutefish-compositor"
  printf "2026.12.r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

prepare() {
  cd "${srcdir}/cutefish-toolkit"
  [ -d "third_party/skia" ] || ./scripts/fetch-skia.sh

  cd "${srcdir}/cutefish-framework"
  [ -d "third_party/pdfium" ] || ./scripts/fetch-pdfium.sh

  sed -i 's/handleThemeChange(window)/handleThemeChange()/g' \
    "${srcdir}/qt-plugins/platformtheme/platformtheme.cpp"

  rm -f "${srcdir}/cutefish-computer-use/.cargo/config.toml"
}

build() {
  export CFLAGS+=" -ffile-prefix-map=${srcdir}=/usr/src/debug/${pkgname}"
  export CXXFLAGS+=" -ffile-prefix-map=${srcdir}=/usr/src/debug/${pkgname}"
  local _stage="${srcdir}/stage"
  local _ical_prefix="${srcdir}/deps/libical"
  mkdir -p "${_stage}/usr" "${_ical_prefix}"

  # Compila libical 3.0.18 puramente estática (sem .so) para o aplicativo calendar
  cmake -S "${srcdir}/libical" -B "${srcdir}/build-libical" \
    -DCMAKE_INSTALL_PREFIX="${_ical_prefix}" \
    -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
    -DBUILD_SHARED_LIBS=OFF \
    -DSTATIC_ONLY=ON \
    -DICAL_GLIB=OFF \
    -DENABLE_GTK_DOC=OFF \
    -DICAL_BUILD_DOCS=OFF \
    -DBUILD_TESTING=OFF
  cmake --build "${srcdir}/build-libical"
  cmake --install "${srcdir}/build-libical"

  local _cmake_order=(
    cutefish-toolkit
    cutefish-framework
    qt-plugins
    icons
    cutefish-core
    filemanager
    terminal
    xdg-desktop-portal-cutefish
    settings
    system-monitor
    text-editor
    video-player
    calculator
    preview
    calendar
    cutefish-compositor
    wallpapers
    cutefish-dm
  )

  for _repo in "${_cmake_order[@]}"; do
    printf "==> Compilando %s...\n" "${_repo}"
    local _extra_flags=()
    if [[ "${_repo}" == "calendar" ]]; then
      _extra_flags+=("-DCMAKE_PREFIX_PATH=${_stage}/usr;${_ical_prefix}")
    else
      _extra_flags+=("-DCMAKE_PREFIX_PATH=${_stage}/usr")
    fi

    cmake -S "${srcdir}/${_repo}" -B "${srcdir}/build-${_repo}" \
      -DCMAKE_INSTALL_PREFIX=/usr \
      -DCMAKE_INSTALL_LIBEXECDIR=lib \
      -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_TESTING=OFF \
      -DQT_PATHS_EXECUTABLE=/usr/lib/qt6/bin/qtpaths \
      "${_extra_flags[@]}"

    cmake --build "${srcdir}/build-${_repo}"
    DESTDIR="${_stage}" cmake --install "${srcdir}/build-${_repo}"
  done

  printf "==> Compilando cutefish-computer-use...\n"
  cd "${srcdir}/cutefish-computer-use"
  cargo build --release
}

package() {
  cp -a "${srcdir}/stage/." "${pkgdir}/"

  if [ -d "${pkgdir}/usr/libexec" ]; then
    mkdir -p "${pkgdir}/usr/lib"
    mv "${pkgdir}/usr/libexec/"* "${pkgdir}/usr/lib/"
    rmdir "${pkgdir}/usr/libexec"
    grep -rl "/usr/libexec" "${pkgdir}" | xargs -r sed -i "s|/usr/libexec|/usr/lib|g"
  fi

  install -Dm755 "${srcdir}/cutefish-computer-use/target/release/cutefish-computer-use" \
    "${pkgdir}/usr/bin/cutefish-computer-use"

  install -Dm644 "${srcdir}/cutefish-compositor/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
