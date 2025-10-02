import streamlit as st
import numpy as np
import matplotlib.pyplot as plt
import sympy as sp

# 🎀 앱 제목
st.set_page_config(page_title="함수팡팡!", page_icon="🎀", layout="centered")
st.title("🎀 함수팡팡! 그래프 놀이터")
st.markdown("귀여운 함수 그래프와 함께 수학 여행을 떠나요! 🐣")

# 🎈 기본 함수 목록
default_functions = {
    "1차 함수": "x",
    "2차 함수": "x**2",
    "삼각 함수": "sp.sin(x)",
    "지수 함수": "sp.exp(x)",
    "로그 함수": "sp.log(x)"
}

# 🧁 사이드바: 함수 선택
st.sidebar.header("🍭 기본 함수 선택")
selected_func_name = st.sidebar.selectbox("함수를 골라보세요!", list(default_functions.keys()))
selected_func_expr = default_functions[selected_func_name]

# 🍬 사용자 함수 입력
st.subheader("🍬 직접 함수를 입력해보세요!")
user_input = st.text_input("예: x**2 + 2*x - 3", value=selected_func_expr)

# 📈 그래프 그리기
x_vals = np.linspace(-10, 10, 400)
x = sp.Symbol('x')
try:
    func = sp.sympify(user_input)
    y_vals = [float(func.subs(x, val)) for val in x_vals]

    fig, ax = plt.subplots()
    ax.plot(x_vals, y_vals, color="#FF69B4", linewidth=2)
    ax.grid(True)
    ax.set_title("🎀 함수 그래프", fontsize=14)
    st.pyplot(fig)

    # 📚 개념 설명
    st.markdown(f"### 📚 개념 설명: {selected_func_name}")
    concept_dict = {
        "1차 함수": "직선 형태로, 기울기와 y절편이 중요해요!",
        "2차 함수": "포물선 모양으로, 꼭짓점과 축이 핵심이에요!",
        "삼각 함수": "주기적인 파형으로, sin/cos/tan의 성질을 알아야 해요!",
        "지수 함수": "빠르게 증가하거나 감소하는 곡선이에요!",
        "로그 함수": "천천히 증가하며, 역함수로 지수함수와 연결돼요!"
    }
    st.info(concept_dict.get(selected_func_name, "이 함수는 특별한 성질을 가지고 있어요!"))

    # 🧩 연습 문제
    st.markdown("### 🧩 연습 문제")
    if selected_func_name == "2차 함수":
        st.markdown("1️⃣ 이 함수의 꼭짓점 좌표는 무엇인가요?")
        st.markdown("2️⃣ x축과 만나는 점(근)은 몇 개인가요?")
    elif selected_func_name == "삼각 함수":
        st.markdown("1️⃣ sin(x)의 주기는 얼마인가요?")
        st.markdown("2️⃣ cos(x)의 최대값은 얼마인가요?")
    else:
        st.markdown("1️⃣ 이 함수의 그래프는 증가인가요? 감소인가요?")
        st.markdown("2️⃣ x=0일 때 함수값은 얼마인가요?")

except Exception as e:
    st.error("함수 입력이 잘못되었어요! 예: x**2 + 2*x")

# 🐣 귀여운 마무리
st.markdown("---")
st.markdown("함수랑 놀아줘서 고마워요! 🎀 다음엔 더 어려운 함수도 도전해볼까요?")