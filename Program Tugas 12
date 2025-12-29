import streamlit as st
import pandas as pd

# =====================
# TITLE
# =====================
st.title("Tugas Analisis Data Penjualan Ahmad Fauzi(4232401023)")

# =====================
# HEADER
# =====================
st.header("Analisis Data Penjualan")

# =====================
# SUBHEADER
# =====================
st.subheader("Data Penjualan Bulanan")

# =====================
# TEXT (PARAGRAF)
# =====================
st.text(
    "Halaman ini dibuat menggunakan Streamlit untuk menampilkan "
    "contoh data penjualan dalam bentuk tabel dan grafik. "
    "Streamlit memudahkan pembuatan web berbasis Python."
)

# =====================
# CAPTION
# =====================
st.caption("Contoh dashboard sederhana tanpa matplotlib")

# =====================
# CODE (POTONGAN KODE)
# =====================
st.code("""
import streamlit as st
st.title("Hello Streamlit")
""", language="python")

# =====================
# DATA FRAME (TABEL)
# =====================
data = {
    "Bulan": ["Januari", "Februari", "Maret", "April"],
    "Penjualan": [120, 150, 100, 180]
}

df = pd.DataFrame(data)

st.subheader("Tabel Data Penjualan")
st.dataframe(df)

# =====================
# CHART (GRAFIK)
# =====================
st.subheader("Grafik Penjualan")
st.line_chart(df.set_index("Bulan"))

