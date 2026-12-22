# Tmux

Tmux là một terminal multiplexer, tức là một công cụ cho phép chúng ta chạy và quản lý nhiều phiên làm việc trong cùng một cửa sổ terminal. Điều này rất hữu ích khi chúng ta làm việc trên nhiều tác vụ hoặc muốn duy trì các phiên làm việc lâu dài mà không sợ mất tiến trình khi bị ngắt kết nối.

- Chạy với nhiều session trong cùng một cửa sổ terminal.
- Chia cửa sổ thành nhiều phần.
- Tạo các sesion và cửa sổ làm việc độc lập.
- Chạy các ứng dụng mà không lo bị mất dữ liệu khi kết nối lại.
Trong tmux, prefix mặc định là Ctrl-b, nhưng cấu hình này đổi thành Ctrl-a.

```
unbind C-b
set -g prefix C-a
bind C-a send-prefix
```

## Cài đặt - Installation

### macOS (branch `macos`)

```bash
brew install tmux
git clone -b macos git@github.com:nulldoot2k/tmux.git "$HOME/.config/tmux"
mkdir -p "$HOME/.config" "$HOME/.tmux/plugins"
ln -sfn "$HOME/.config/tmux/tmux.conf" "$HOME/.tmux.conf"
git clone --depth 1 https://github.com/tmux-plugins/tpm.git "$HOME/.tmux/plugins/tpm"
tmux new-session -s main
```

Clipboard macOS đã dùng `pbcopy`. Phím copy trong tmux: `Ctrl-a [` → `v` → `y`; paste: `Ctrl-a ]`.

Trên Terminal macOS, bật `Terminal → Settings → Profiles → Keyboard → Use Option as Meta key` để dùng `Option` như `Alt`. Cấu hình branch `macos` dùng `Option + 1…9` để chuyển trực tiếp giữa các window/tab trong session hiện tại. Đây là window, không phải tmux session.

```bash
sudo apt-get install tmux

cat << EOF > ~/.tmux.conf
source-file ~/.config/tmux/tmux.conf
EOF
```

Thiết lập nhanh

~~~bash
git clone https://github.com/nulldoot2k/tmux.git ~/.config/tmux
mkdir -p ~/.tmux/plugins
git clone https://github.com/tmux-plugins/tpm.git ~/.tmux/plugins/tpm
tmux
~~~

## Phím tắt - keyword

Để bắt đầu một phiên làm việc với tmux, chúng ta chỉ cần gõ: **tmux**

Tạo phiên (session) mới
```
tmux new-session -s session_name
```
Liệt kê các phiên đang chạy
```
tmux list-sessions
```
Chuyển giữa các phiên
```
tmux switch -t session_name or tmux ls
```

Xóa 1 phiên session

```
tmux kill-session -t <session>
```

Tách khỏi phiên
```
<prefix> + d
```

Kết thúc một phiên

```
exit or Ctr + d
```

Tạo cửa sổ mới

```
<prefix> + c
```

Di chuyển giữa các window

```
<prefix> + n  (next window)
<prefix> + p  (previous window)
or
Option(hold) + <number>(1...9)
```

Chia cửa sổ theo chiều dọc:

```
<prefix> + " or <prefix> + \
```

Chia cửa sổ theo chiều ngang:

```
<prefix> + % or <prefix> + -
```

Chi tiết

```
bind '\' split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"
```

Di chuyển giữa các pane

```
<prefix> + <arrow key> or <prefix> + <j,k,h,l>
```

Chi tiết

```
# Di chuyển giữa các pane, Không sử dụng Alt để di chuyển sang các pane do có sự trùng lặp với nvim
bind H select-pane -L    # Di chuyển sang pane bên trái khi nhấn Ctrl+b H
bind J select-pane -D    # Di chuyển sang pane dưới khi nhấn Ctrl+b J
bind K select-pane -U    # Di chuyển sang pane trên khi nhấn Ctrl+b K
bind L select-pane -R    # Di chuyển sang pane bên phải khi nhấn Ctrl+b L
```

Tăng size cho từng pane

```
<prefix> + <Shift-h/j/k/l>
```

Chi tiết

```
# Các phím này có prefix, nên không tranh với Shift-h/j/k/l của Neovim.
bind H resize-pane -L 2    # Thu nhỏ pane theo chiều ngang (trái)
bind J resize-pane -D 2    # Mở rộng pane theo chiều dọc (xuống)
bind K resize-pane -U 2    # Mở rộng pane theo chiều dọc (lên)
bind L resize-pane -R 2    # Mở rộng pane theo chiều ngang (phải)
```

Đổi tên cửa sổ

```
<prefix> + ,
```

Hiển thị danh sách các cửa sổ

```
<prefix> + w
```

Chia lại cửa sổ

```
<prefix> + q
```

Thay đổi cài đặt cho tmux

```
<prefix> + S
```

Zoom vào pane hiện tại, làm cho nó chiếm toàn bộ cửa sổ.

```
<prefix> z
```

Đồng bộ hóa các pane trong một cửa sổ

```
<prefix> Ctr_y
```

Chi tiết

```
# Chạy prefix sau đó giữ Ctr nhấn phím y
bind C-Y set-window-option synchronize-panes
```

Sao chép và dán nội dung trên Console

```
<prefix> [ y
```

Chi tiết

```
Để vào chế độ copy-mode-vi, bạn có thể nhấn <prefix> rồi nhấn [
Chế độ này cho phép bạn di chuyển con trỏ (sử dụng các phím vi như h, j, k, l), và chọn văn bản.
Sau khi chọn xong văn bản, bạn có thể nhấn y (theo cấu hình trên) để sao chép văn bản đã chọn.
Khi bạn nhấn y, tmux sẽ sao chép nội dung đã chọn và hủy chế độ copy-mode (thoát khỏi chế độ chọn).
Cuối cùng để dán nội dung đã sao chép, bạn có thể nhấn <prefix> rồi nhấn ] để dán nội dung vào nơi con trỏ hiện tại.
Lưu ý:
- Chỉ hoạt động trên terminal tmux console.
- Có thể dùng con lăn chuột bôi đen sau đó phím tắt 'y' để sao chép và <prefix> ] để paste.

Trên macOS, nhấn và thả `Control-a` trước, sau đó mới nhấn phím `[` hoặc `Space`; không giữ `Control` khi nhấn phím tiếp theo. Nếu đúng, thanh trạng thái sẽ hiện `COPY MODE`.
```

## Connect Remote SSH
1. Client add public-key to Server

2. Server create session

```
tmux new-session -s session_name
```

3. Client connect to window tmux of Server

```
ssh <hostname> -t tmux <session_of_server>
```

## Tmux và Neovim không xung đột phím

Các phím điều hướng và resize của tmux đều yêu cầu prefix `Ctrl-a`:

```text
Ctrl-a h/j/k/l       tmux chuyển pane
Ctrl-a H/J/K/L       tmux resize pane
Ctrl-h/j/k/l         Neovim chuyển cửa sổ
Shift-h/j/k/l        Neovim resize cửa sổ
```

Vì vậy không được đổi các binding tmux trên thành `bind -n` nếu muốn giữ trải nghiệm Neovim. `Alt-1..9` là phím không prefix để chuyển tmux window; Neovim hiện không dùng nhóm phím này.

## Công cụ khác ngoài Tmux - Byobu

Byobu là 1 trình hỗ trợ terminal. Nó mang đến nhiều chức năng hữu ích như chia đôi màn hình, mở tab nhanh,… (Mở windoư giống tmux)

Cài đặt boybu

```
apt-get install -y byobu
```

Phím tắt

F6 Detached (Thoát khỏi tiến trình mà không kill session)

Shift F2 (Mở thêm pane nằm ngang)

Ctr F2 (Mở thêm pane nằm dọc)

Shift + Mũi tên Trái/Phải (Đổi qua lại giữa các màn hình)

exit (Đóng một cửa sổ hay tab)

F8 (Đổi tên window)
