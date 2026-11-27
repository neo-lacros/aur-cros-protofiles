# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-protofiles
pkgver=160.0.8166.0
pkgrel=1
pkgdesc='ChromiumOS device and user policy protobuf definitions'
arch=('any')
url='https://chromium.googlesource.com/chromium/src/components/policy'
license=('BSD-3-Clause' 'Apache-2.0')
depends=()
makedepends=('git' 'python' 'python-six' 'python-yaml')
checkdepends=('protobuf')

_local_policy_dir=""
_local_pm_dir=""
_local_se_dir=""

_resolve_local_src() {
  _local_policy_dir=""
  _local_pm_dir=""
  _local_se_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    local _base=""
    if _base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)"; then
      if [[ -d "${_base}/tree/src/chromium/src/components/policy" \
         && -d "${_base}/tree/src/chromium/src/third_party/private_membership" \
         && -d "${_base}/tree/src/chromium/src/third_party/shell-encryption" ]]; then
        _local_policy_dir="${_base}/tree/src/chromium/src/components/policy"
        _local_pm_dir="${_base}/tree/src/chromium/src/third_party/private_membership"
        _local_se_dir="${_base}/tree/src/chromium/src/third_party/shell-encryption"
      elif [[ -d "${_base}/src/chromium/src/components/policy" \
           && -d "${_base}/src/chromium/src/third_party/private_membership" \
           && -d "${_base}/src/chromium/src/third_party/shell-encryption" ]]; then
        _local_policy_dir="${_base}/src/chromium/src/components/policy"
        _local_pm_dir="${_base}/src/chromium/src/third_party/private_membership"
        _local_se_dir="${_base}/src/chromium/src/third_party/shell-encryption"
      elif [[ -d "${_base}/chromium/src/components/policy" \
           && -d "${_base}/chromium/src/third_party/private_membership" \
           && -d "${_base}/chromium/src/third_party/shell-encryption" ]]; then
        _local_policy_dir="${_base}/chromium/src/components/policy"
        _local_pm_dir="${_base}/chromium/src/third_party/private_membership"
        _local_se_dir="${_base}/chromium/src/third_party/shell-encryption"
      elif [[ -d "${_base}/components/policy" \
           && -d "${_base}/third_party/private_membership" \
           && -d "${_base}/third_party/shell-encryption" ]]; then
        _local_policy_dir="${_base}/components/policy"
        _local_pm_dir="${_base}/third_party/private_membership"
        _local_se_dir="${_base}/third_party/shell-encryption"
      fi
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_policy_dir}" ]]; then
  source=('LICENSE')
  sha256sums=('8c19aaf4ec1d6a59bb2c946461110cc5aac2bdc5b9d2d79336e46354fc9f1d8a')
else
  source=(
    "policy::git+https://chromium.googlesource.com/chromium/src/components/policy.git#branch=main"
    "private_membership::git+https://chromium.googlesource.com/chromium/src/third_party/private_membership.git#branch=main"
    "shell-encryption::git+https://chromium.googlesource.com/chromium/src/third_party/shell-encryption.git#branch=main"
    'LICENSE'
  )
  sha256sums=(
    'SKIP'
    'SKIP'
    'SKIP'
    '8c19aaf4ec1d6a59bb2c946461110cc5aac2bdc5b9d2d79336e46354fc9f1d8a'
  )
fi

prepare() {
  local _src_policy="${srcdir}/policy"
  local _src_pm="${srcdir}/private_membership"
  local _src_se="${srcdir}/shell-encryption"

  _resolve_local_src
  if [[ -n "${_local_policy_dir}" ]]; then
    _src_policy="${_local_policy_dir}"
    _src_pm="${_local_pm_dir}"
    _src_se="${_local_se_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work/policy" "${srcdir}/work/private_membership" "${srcdir}/work/shell-encryption"

  tar -C "${_src_policy}" --exclude='./.git' --exclude='__pycache__' --exclude='*.pyc' -cf - \
    proto resources/policy_templates.py resources/templates tools/generate_policy_source.py test_support/remote_commands_service.proto \
    | tar -C "${srcdir}/work/policy" -xf -
  tar -C "${_src_pm}" --exclude='./.git' -cf - \
    LICENSE src/private_membership.proto src/private_membership_rlwe.proto \
    | tar -C "${srcdir}/work/private_membership" -xf -
  tar -C "${_src_se}" --exclude='./.git' -cf - \
    src/LICENSE src/serialization.proto \
    | tar -C "${srcdir}/work/shell-encryption" -xf -
}

build() {
  rm -rf "${srcdir}/out"
  mkdir -p "${srcdir}/out"

  local _policy_dir="${srcdir}/work/policy"
  local _chrome_major="${pkgver%%.*}"

  (
    cd "${_policy_dir}/resources"
    PYTHONDONTWRITEBYTECODE=1 python3 ./policy_templates.py \
      --dest="${srcdir}/out/generated_policy_templates.json"
  )

  (
    cd "${srcdir}/out"
    PYTHONDONTWRITEBYTECODE=1 python3 "${_policy_dir}/tools/generate_policy_source.py" \
      --cloud-policy-protobuf="cloud_policy.proto" \
      --chrome-version-major="${_chrome_major}" \
      --policy-templates-file="generated_policy_templates.json" \
      --target-platform="chrome_os"
  )
}

check() {
  # Guard against upstream proto additions/removals under components/policy/proto (matches protofiles-9999.ebuild).
  local _expected_policy_protos _actual_policy_protos
  _expected_policy_protos="$(printf '%s\n' \
    chrome_device_policy.proto \
    chrome_extension_policy.proto \
    device_management_backend.proto \
    install_attributes.proto \
    policy_common_definitions.proto \
    policy_signing_key.proto \
    secure_connect.proto | LC_ALL=C sort)"
  _actual_policy_protos="$(find "${srcdir}/work/policy/proto" -maxdepth 1 -type f -name '*.proto' -printf '%f\n' | LC_ALL=C sort)"
  if [[ "${_actual_policy_protos}" != "${_expected_policy_protos}" ]]; then
    echo "ERROR: Upstream policy/proto/*.proto set drifted!" >&2
    diff -u <(printf '%s\n' "${_expected_policy_protos}") <(printf '%s\n' "${_actual_policy_protos}") >&2 || true
    return 1
  fi

  rm -rf "${srcdir}/check_proto" "${srcdir}/check_cpp"
  mkdir -p "${srcdir}/check_proto" "${srcdir}/check_cpp"

  local _f
  for _f in \
    "${srcdir}/work/policy/proto/chrome_device_policy.proto" \
    "${srcdir}/work/policy/proto/chrome_extension_policy.proto" \
    "${srcdir}/work/policy/proto/device_management_backend.proto" \
    "${srcdir}/work/policy/proto/install_attributes.proto" \
    "${srcdir}/work/policy/proto/policy_common_definitions.proto" \
    "${srcdir}/work/policy/proto/policy_signing_key.proto" \
    "${srcdir}/work/policy/proto/secure_connect.proto" \
    "${srcdir}/work/policy/test_support/remote_commands_service.proto" \
    "${srcdir}/work/private_membership/src/private_membership.proto" \
    "${srcdir}/work/private_membership/src/private_membership_rlwe.proto" \
    "${srcdir}/work/shell-encryption/src/serialization.proto" \
    "${srcdir}/out/cloud_policy.proto"
  do
    cp "${_f}" "${srcdir}/check_proto/${_f##*/}"
  done

  for _f in "${srcdir}/check_proto"/*.proto; do
    protoc -I"${srcdir}/check_proto" --descriptor_set_out=/dev/null "${_f}"
  done

  protoc -I"${srcdir}/check_proto" --cpp_out="${srcdir}/check_cpp" "${srcdir}/check_proto"/*.proto
}

package() {
  local _proto_dir="${pkgdir}/usr/include/proto"
  local _share_dir="${pkgdir}/usr/share/protofiles"

  install -d -m755 "${_proto_dir}" "${_share_dir}"

  local _f
  for _f in \
    "${srcdir}/work/policy/proto/chrome_device_policy.proto" \
    "${srcdir}/work/policy/proto/chrome_extension_policy.proto" \
    "${srcdir}/work/policy/proto/device_management_backend.proto" \
    "${srcdir}/work/policy/proto/install_attributes.proto" \
    "${srcdir}/work/policy/proto/policy_common_definitions.proto" \
    "${srcdir}/work/policy/proto/policy_signing_key.proto" \
    "${srcdir}/work/policy/proto/secure_connect.proto" \
    "${srcdir}/work/policy/test_support/remote_commands_service.proto" \
    "${srcdir}/work/private_membership/src/private_membership.proto" \
    "${srcdir}/work/private_membership/src/private_membership_rlwe.proto" \
    "${srcdir}/work/shell-encryption/src/serialization.proto" \
    "${srcdir}/out/cloud_policy.proto"
  do
    install -Dm644 "${_f}" "${_proto_dir}/${_f##*/}"
    install -Dm644 "${_f}" "${_share_dir}/${_f##*/}"
  done

  install -Dm644 "${srcdir}/out/generated_policy_templates.json" \
    "${pkgdir}/usr/share/policy_resources/generated_policy_templates.json"
  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${srcdir}/work/private_membership/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.private_membership"
  install -Dm644 "${srcdir}/work/shell-encryption/src/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.shell-encryption"
}
