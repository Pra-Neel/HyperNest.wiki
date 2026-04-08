#!/usr/bin/env bash
# =============================================================================
#  🪺 HyprNest Install Script
#  Arch Linux post-install automation for the HyprNest Hyprland rice.
#  Repo: https://github.com/shu8h0-null/HyprNest
# =============================================================================

set -e
set -o pipefail

# =============================================================================
# COLORS & LOGGING
# =============================================================================

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
BOLD='\033[1m'
RESET='\033[0m'

LOG_FILE="$HOME/hyprnest-install.log"

log()     { echo -e "${GREEN}[INFO]${RESET}  $*" | tee -a "$LOG_FILE"; }
warn()    { echo -e "${YELLOW}[WARN]${RESET}  $*" | tee -a "$LOG_FILE"; }
error()   { echo -e "${RED}[ERROR]${RESET} $*" | tee -a "$LOG_FILE"; exit 1; }
section() { echo -e "\n${BOLD}${CYAN}==> $*${RESET}" | tee -a "$LOG_FILE"; echo "" ; }

confirm() {
    echo -e "${YELLOW}[?]${RESET} $* [y/N]: "
    read -r _ans
    [[ "$_ans" =~ ^[Yy]$ ]]
}

# =============================================================================
# CONSTANTS
# =============================================================================

HYPRNEST_REPO="https://github.com/shu8h0-null/HyprNest.git"
HYPRNEST_DIR="$HOME/HyprNest"
ZSH_PLUGIN_DIR="$HOME/.local/share/zsh-plugins"
LOCAL_BIN="$HOME/.local/bin"

# All packages are installed via yay (handles both pacman + AUR transparently)
PACKAGES=(
    # Utilities
    jq
    ripgrep
    lsd
    fastfetch
    btop
    cava
    thefuck
    brightnessctl
    playerctl
    ffmpeg
    gammastep

    # Audio
    alsa-utils
    sof-firmware
    pipewire
    wireplumber
    pipewire-alsa
    pipewire-pulse

    # Bluetooth
    blueman
    bluez
    bluez-utils

    # Wayland / Hyprland
    hyprland
    hyprlock
    waybar
    rofi-wayland
    swww
    grim
    slurp
    wl-clipboard
    xdg-utils
    xdg-user-dirs

    # GTK / Theming
    gtk3
    libdbusmenu-glib
    libdbusmenu-gtk3
    gtk-layer-shell
    nwg-look
    gradience

    # Notifications
    dunst

    # Terminal / Editor
    kitty
    neovim

    # File manager
    thunar
    thunar-volman
    tumbler
    gvfs

    # Media
    vlc
    swayimg

    # Wallpaper
    waypaper

    # Browser
    firefox

    # Shell & prompt
    zsh
    starship

    # Fonts
    ttf-jetbrains-mono-nerd
    ttf-victor-mono-nerd
    adobe-source-han-sans-jp-fonts
    otf-opendyslexic-nerd

    # Build tools (required to build eww from source)
    base-devel
    git
    curl
    wget
    cargo
    rust
)

ZSH_PLUGINS=(
    "zsh-syntax-highlighting|https://github.com/zsh-users/zsh-syntax-highlighting.git"
    "zsh-autosuggestions|https://github.com/zsh-users/zsh-autosuggestions.git"
    "supercharge|https://github.com/zap-zsh/supercharge.git"
)

# =============================================================================
# PRE-FLIGHT CHECKS
# =============================================================================

preflight_checks() {
    section "Running pre-flight checks"

    # Must not be root
    if [[ "$EUID" -eq 0 ]]; then
        error "Do not run this script as root. Run as your normal user with sudo access."
    fi

    # Must have sudo
    if ! sudo -v &>/dev/null; then
        error "This script requires sudo privileges."
    fi

    # Keep sudo alive
    (while true; do sudo -n true; sleep 55; done) &
    _SUDO_PID=$!
    trap 'kill "$_SUDO_PID" 2>/dev/null; echo ""' EXIT

    # Must have internet
    if ! ping -c 1 -W 3 archlinux.org &>/dev/null; then
        error "No internet connection. Please connect and re-run."
    fi

    log "All pre-flight checks passed."
}

# =============================================================================
# STEP 1 — SYSTEM UPDATE
# =============================================================================

update_system() {
    section "Updating system (pacman -Syu)"
    sudo pacman -Syu --noconfirm
    log "System updated."
}

# =============================================================================
# STEP 2 — INSTALL YAY
# =============================================================================

install_yay() {
    section "Installing yay (AUR helper)"

    if command -v yay &>/dev/null; then
        log "yay is already installed — skipping."
        return
    fi

    local _tmp="/tmp/yay-hyprnest-build"
    rm -rf "$_tmp"
    git clone https://aur.archlinux.org/yay.git "$_tmp"
    pushd "$_tmp" > /dev/null
    makepkg -si --noconfirm
    popd > /dev/null
    rm -rf "$_tmp"
    log "yay installed."
}

# =============================================================================
# STEP 3 — INSTALL PACKAGES
# =============================================================================

install_packages() {
    section "Installing packages (via yay)"

    local to_install=()
    for pkg in "${PACKAGES[@]}"; do
        if yay -Qi "$pkg" &>/dev/null 2>&1; then
            log "  [skip] $pkg"
        else
            to_install+=("$pkg")
        fi
    done

    if [[ ${#to_install[@]} -eq 0 ]]; then
        log "All packages already installed."
        return
    fi

    log "Packages to install: ${to_install[*]}"
    yay -S --noconfirm --needed "${to_install[@]}"
    log "Package installation complete."
}

# =============================================================================
# STEP 4 — ENABLE SERVICES
# =============================================================================

setup_services() {
    section "Enabling system services"

    local services=( NetworkManager bluetooth )

    for svc in "${services[@]}"; do
        if systemctl is-enabled --quiet "$svc" 2>/dev/null; then
            log "  [skip] $svc already enabled"
        else
            log "  Enabling $svc..."
            sudo systemctl enable "$svc"
        fi

        if systemctl is-active --quiet "$svc" 2>/dev/null; then
            log "  [skip] $svc already running"
        else
            log "  Starting $svc..."
            sudo systemctl start "$svc"
        fi
    done

    log "Services configured."
}

# =============================================================================
# STEP 5 — ZSH PLUGINS
# =============================================================================

install_zsh_plugins() {
    section "Installing zsh plugins into $ZSH_PLUGIN_DIR"

    mkdir -p "$ZSH_PLUGIN_DIR"

    for entry in "${ZSH_PLUGINS[@]}"; do
        local name="${entry%%|*}"
        local url="${entry##*|}"
        local dest="$ZSH_PLUGIN_DIR/$name"

        if [[ -d "$dest" ]]; then
            log "  [skip] $name already present — pulling latest..."
            git -C "$dest" pull --ff-only 2>/dev/null || warn "Could not update $name"
        else
            log "  Cloning $name..."
            git clone --depth=1 "$url" "$dest"
        fi
    done

    log "ZSH plugins ready."
}

# =============================================================================
# STEP 6 — SET ZSH AS DEFAULT SHELL
# =============================================================================

setup_zsh_shell() {
    section "Setting zsh as default shell"

    local _zsh
    _zsh="$(command -v zsh)"

    if [[ "$SHELL" == "$_zsh" ]]; then
        log "zsh is already the default shell — skipping."
    else
        chsh -s "$_zsh"
        log "Default shell changed to zsh (takes effect on next login)."
    fi
}

# =============================================================================
# STEP 7 — BUILD & INSTALL EWW
# =============================================================================

install_eww() {
    section "Installing eww (Elkowar's Wacky Widgets)"

    mkdir -p "$LOCAL_BIN"

    if [[ -f "$LOCAL_BIN/eww" ]]; then
        log "eww already found at $LOCAL_BIN/eww — skipping build."
        return
    fi

    log "Building eww from source for Wayland (this will take a while)..."

    local _src="/tmp/eww-hyprnest-build"
    rm -rf "$_src"
    git clone --depth=1 https://github.com/elkowar/eww.git "$_src"
    pushd "$_src" > /dev/null

    cargo build --release --no-default-features --features wayland

    if [[ -f "target/release/eww" ]]; then
        cp target/release/eww "$LOCAL_BIN/eww"
        chmod +x "$LOCAL_BIN/eww"
        log "eww binary installed to $LOCAL_BIN/eww"
    else
        error "eww build failed — binary not found after cargo build."
    fi

    popd > /dev/null
    rm -rf "$_src"

    # Ensure ~/.local/bin is in PATH (append to .zshrc only once)
    if ! grep -qF 'export PATH="$HOME/.local/bin:$PATH"' "$HOME/.zshrc" 2>/dev/null; then
        echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zshrc"
        log "Added ~/.local/bin to PATH in .zshrc"
    fi
}

# =============================================================================
# STEP 8 — CLONE HYPRNEST & COPY DOTFILES
# =============================================================================

setup_dotfiles() {
    section "Cloning HyprNest repository"

    # --- Clone or update ---
    if [[ -d "$HYPRNEST_DIR/.git" ]]; then
        log "HyprNest already cloned — pulling latest..."
        git -C "$HYPRNEST_DIR" pull --ff-only || warn "Could not pull; continuing with existing clone."
    else
        git clone "$HYPRNEST_REPO" "$HYPRNEST_DIR"
        log "Cloned HyprNest into $HYPRNEST_DIR"
    fi

    # --- Copy .config ---
    section "Copying .config"
    if [[ -d "$HYPRNEST_DIR/.config" ]]; then
        if confirm "This will merge HyprNest configs into ~/.config. Continue?"; then
            cp -r "$HYPRNEST_DIR/.config/"* "$HOME/.config/"
            log ".config copied."
        else
            warn "Skipped .config copy."
        fi
    else
        warn "No .config directory found in repo — skipping."
    fi

    # --- Copy Pictures (optional) ---
    section "Copying Pictures (wallpapers)"
    if [[ -d "$HYPRNEST_DIR/Pictures" ]]; then
        if confirm "Copy HyprNest wallpapers to ~/Pictures?"; then
            mkdir -p "$HOME/Pictures"
            cp -r "$HYPRNEST_DIR/Pictures/"* "$HOME/Pictures/"
            log "Pictures copied."
        else
            warn "Skipped Pictures copy."
        fi
    else
        warn "No Pictures directory in repo — skipping."
    fi

    # --- Copy .zshrc ---
    section "Copying .zshrc"
    if [[ -f "$HYPRNEST_DIR/.zshrc" ]]; then
        if [[ -f "$HOME/.zshrc" ]]; then
            if confirm "~/.zshrc already exists. Overwrite with HyprNest version?"; then
                cp "$HYPRNEST_DIR/.zshrc" "$HOME/.zshrc"
                log ".zshrc replaced."
            else
                warn "Skipped .zshrc copy."
            fi
        else
            cp "$HYPRNEST_DIR/.zshrc" "$HOME/.zshrc"
            log ".zshrc copied."
        fi
    else
        warn "No .zshrc in repo — skipping."
    fi

    # Update XDG user directories
    xdg-user-dirs-update
    log "XDG user dirs updated."
}

# =============================================================================
# SUMMARY
# =============================================================================

print_summary() {
    echo ""
    echo -e "${BOLD}${GREEN}╔══════════════════════════════════════════════════╗${RESET}"
    echo -e "${BOLD}${GREEN}║   🪺  HyprNest installation complete!  🪺        ║${RESET}"
    echo -e "${BOLD}${GREEN}╚══════════════════════════════════════════════════╝${RESET}"
    echo ""
    echo -e "  ${CYAN}Log file  :${RESET}  $LOG_FILE"
    echo -e "  ${CYAN}Dotfiles  :${RESET}  $HYPRNEST_DIR"
    echo -e "  ${CYAN}eww binary:${RESET}  $LOCAL_BIN/eww"
    echo -e "  ${CYAN}ZSH plugins:${RESET} $ZSH_PLUGIN_DIR"
    echo ""
    echo -e "  ${YELLOW}Optional next steps:${RESET}"
    echo -e "    • Configure GTK theme with ${BOLD}nwg-look${RESET}"
    echo -e "    • Customise Libadwaita apps with ${BOLD}Gradience${RESET}"
    echo -e "    • Install ${BOLD}decay-gtk${RESET} for the GTK theme shown in the showcase"
    echo ""
    echo -e "  ${BOLD}Reboot now: ${RED}sudo reboot${RESET}"
    echo ""
}

# =============================================================================
# MAIN
# =============================================================================

main() {
    # Initialise log
    mkdir -p "$(dirname "$LOG_FILE")"
    echo "=== HyprNest Install Log — $(date) ===" > "$LOG_FILE"

    echo -e "${BOLD}${CYAN}"
    echo "   🪺  HyprNest — Hyprland Rice for Arch Linux  🪺"
    echo -e "${RESET}"

    preflight_checks
    update_system
    install_yay
    install_packages
    setup_services
    install_zsh_plugins
    setup_zsh_shell
    install_eww
    setup_dotfiles
    print_summary
}

main "$@"
