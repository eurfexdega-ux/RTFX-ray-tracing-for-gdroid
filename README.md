# hrx-rt (Gate 0)

Mục tiêu duy nhất của bước này: chứng minh chuỗi **compile → nạp → hiển thị** trên GDroid.

- `src/shaders/hrx_rt_gate0_ps30.fxc`: pixel shader tô đỏ toàn màn hình.
- `src/shaders/hrx_rt_gate0_vs30.fxc`: vertex shader toàn màn hình.
- `.github/workflows/build-vcs.yml`: build ShaderCompile (SCell555) trên Windows runner, biên dịch ps_3_0 / vs_3_0 ra `.vcs`, upload artifact `gate0-vcs`.

## Chưa biết, phải kiểm chứng bằng CI và GDroid

1. ShaderCompile có build được trên `windows-latest` không.
2. Runner có sẵn `fxc.exe` không (log có liệt kê).
3. Shader không có header Valve có được ShaderCompile chấp nhận không.
4. Interface vertex có khớp với `screenspace_general` trong GMod không. Chỉ biết khi chạy trên máy.
