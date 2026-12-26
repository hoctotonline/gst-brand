# GST — Hướng dẫn tích hợp Brand Kit
Phiên bản 1.0.0 | Thiết kế cho kiến trúc gst-client (React), gst-mobile (React Native/Expo) và các dịch vụ xuất tài liệu. Đây là mẫu tích hợp; chưa đọc hay chỉnh trực tiếp source code hiện tại trong lượt này.

## A. Quản trị nguồn tài nguyên
Chọn một nguồn gốc duy nhất (ví dụ thư mục `brand/` trong repo dùng chung hoặc package nội bộ `@gst/brand`). Giữ version `1.0.0`. CI có thể đồng bộ asset cần thiết sang client/mobile, tránh copy nhiều phiên bản ngoài kiểm soát. Không đưa concept, PNG 3200px hoặc PDF vào bundle runtime nếu không cần.

## B. gst-client (ReactJS)
Copy các thư mục `logos/svg/`, `app/`, `icons/svg/`, `graphics/`, `fonts/`, `tokens/` cần dùng vào `public/brand/` (giữ đúng cấu trúc tương đối). Asset logo SVG đã có title; dùng alt theo ngữ cảnh. 
Trong CSS global:
```css
@import url("/brand/tokens/brand.css");
body { font-family: var(--gst-font-family); color: var(--gst-text); background: var(--gst-background); }
button.primary { background: var(--gst-primary); color: var(--gst-on-primary); }
```
Header component (ví dụ React):
```jsx
export function BrandLogo({ dark = false }) {
  const variant = dark ? "white" : "color";
  return (
    <a href="/" aria-label="Gia Sư Online - Trang chủ">
      <img 
        src={`/brand/logos/svg/gst-horizontal-${variant}.svg`}
        alt="Gia Sư Online"
        width="200" height="56"
        style={{ display: "block", objectFit: "contain" }}
      />
    </a>
  );
}
```
Trong HTML head, ưu tiên SVG và ICO fallback theo project:
```html
<link rel="icon" href="/brand/app/favicon.ico" sizes="any">
<link rel="icon" href="/brand/app/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/brand/app/gst-app-icon-square-180.png">
<meta name="theme-color" content="#2455E6">
```
Nếu có PWA, lấy icon fields từ `tokens/pwa-icons.json` để merge vào manifest hiện có; giữ nguyên name/start_url/scope và các thuộc tính nghiệp vụ.

## C. gst-mobile (Expo/React Native)
Copy `fonts`, `app`, các PNG cần thiết và `tokens/brand.ts` vào `assets/brand/` (đường dẫn dưới đây minh họa). Dùng PNG alpha cho logo để không cần plugin SVG.
```tsx
import { Image, View, Text, Pressable } from "react-native";
import { useFonts } from "expo-font";
import { brand } from "./assets/brand/tokens/brand";

export function BrandSample() {
  const [loaded] = useFonts({
    "Manrope-Regular": require("./assets/brand/fonts/Manrope-Regular.ttf"),
    "Manrope-Bold": require("./assets/brand/fonts/Manrope-Bold.ttf"),
  });
  if (!loaded) return null; // tích hợp vào splash/loading thực tế
  return (
    <View style={{ backgroundColor: brand.colors.background, padding: brand.spacing[4] }}>
      <Image
        source={require("./assets/brand/logos/png/gst-horizontal-color-640w.png")}
        accessibilityLabel="Gia Sư Online"
        style={{ width: 200, height: 56 }}
        resizeMode="contain"
      />
      <Text style={{ color: brand.colors.text, fontFamily: "Manrope-Bold", fontSize: 24 }}>
        Lộ trình học tập
      </Text>
      <Pressable accessibilityRole="button" style={{ backgroundColor: brand.colors.primary, padding: 14 }}>
        <Text style={{ color: brand.colors.onPrimary, fontFamily: "Manrope-Bold" }}>Bắt đầu học</Text>
      </Pressable>
    </View>
  );
}
```
App icon store: `app/gst-app-icon-square-1024.png`. Ví dụ trường icon trong cấu hình Expo: trỏ đường dẫn icon về asset này. Icon maskable trong kit dùng cho **PWA**; cấu hình Android adaptive icon (foreground/background riêng) dùng `gst-adaptive-foreground-1024.png` + `#2455E6`, chỉnh theo SDK hiện dùng. Không lấy icon rounded làm icon iOS nếu hệ thống đã mask. 
Kiểm tra build trên thiết bị thực, splash/loading, safe area, dark mode và notch.

## D. gst-learning / video / export
- Phiếu bài tập, báo cáo học tập, chứng nhận: ưu tiên SVG nếu renderer hỗ trợ, nếu không dùng PNG 1600w với alpha.
- Video: end card dùng logo ngang có tagline; nền navy thì bản white. Không đảo màu toàn frame để đổi logo.
- Web tương tác toán: chỉ dùng thiết kế màu cho UI, màu của đồ thị/hình học phải phản ánh ý nghĩa bài học và có legend nếu cần. Không che công thức bằng họa tiết.
- AI content generation: mô tả đúng brand name/slogan và dùng asset logo cố định ở bước compositing, không yêu cầu AI vẽ lại logo.

## E. Review checklist trước khi merge
- Duyệt với owner thương hiệu: đúng tên, slogan, symbol, màu, font.
- Thử màn hình 320, 768 và 1440 px; app mobile sáng/tối; header, login, website, dashboard học sinh.
- Không dùng logo có slogan ở chiều rộng dưới 320px; dùng logo compact ở sidebar.
- Chạy kiểm tra build, typecheck, lint, test ảnh PNG alpha, alt text, kiểm thử contrast; không chỉ nhìn mockup.
- Không chỉnh trực tiếp SVG ở repo downstream; đổi tại nguồn rồi bump version, phát hành lại.
